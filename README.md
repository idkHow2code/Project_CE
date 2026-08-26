# Project CE

Project CE is an object detection and tracking system for collision avoidance. It follows the motion of moving objects in a video feed, predicts imminent collisions, and flags/warns operators before an accident occurs.

## Tech Stack

- **Core application**: Python (object detection & tracking, collision prediction)
- **Object storage**: [RustFS](https://github.com/rustfs/rustfs) — S3-compatible storage for raw frames/clips and datasets
- **Database**: PostgreSQL — for metadata storage of frames/clips and datasets
- **Annotation**: Label Studio — labeling of frames/clips for training data, DB-backed by PostgreSQL
- **ML pipeline & experiment tracking**: ClearML (self-hosted server: apiserver, webserver, fileserver, MongoDB, Elasticsearch, and an internal Redis cache used only by the apiserver) with artifacts/models stored in RustFS, plus a ClearML Agent for running queued training jobs
- **Dev mode**: JupyterLab — for exploration/prototyping before code graduates into a tracked training script

## Architecture

```mermaid
flowchart TB
    CAM(["Camera / Sensor Feed"])

    subgraph Runtime["Project CE Runtime (Python)"]
        DET["Object Detection<br/>& Tracking"]
        PRED["Collision Prediction"]
        ALERT["Operator Alerts<br/>/ Dashboard"]
        DET --> PRED --> ALERT
    end

    subgraph Storage["Data Storage"]
        RUSTFS[("RustFS<br/>frames / clips / datasets<br/>+ ClearML artifacts")]
        PG[("PostgreSQL<br/>events & metadata<br/>+ Label Studio DB")]
    end

    LS["Label Studio<br/>(annotation)"]

    subgraph MLOps["ClearML Server (training & experiment tracking)"]
        CWEB["webserver"]
        CAPI["apiserver"]
        CFS["fileserver"]
        CMONGO[("mongo")]
        CES[("elasticsearch")]
        CREDIS[("redis")]
        AGENT["Agent<br/>(agent-services)"]
        CWEB --> CAPI
        CAPI --> CMONGO
        CAPI --> CES
        CAPI --> CFS
        CAPI --> CREDIS
        AGENT --> CAPI
    end

    CAM --> DET
    DET --> RUSTFS
    DET --> PG

    RUSTFS -->|"sample for labeling"| LS
    LS -->|"annotated data"| RUSTFS

    RUSTFS <-->|"datasets / artifacts / models"| AGENT
    CAPI -->|"trained model"| DET
```

**Flow summary**
1. Camera/sensor frames stream into the Python runtime, which detects and tracks objects and predicts collision risk, raising operator alerts in real time.
2. Frames, clips, and events from the runtime are stored and persisted in RustFS as *blobs*, while *metadata* are stored in PostgreSQL.
3. A sample of stored frames is sent to Label Studio for label annotation; the resulting labeled dataset is written back to RustFS, where it's later split into training and test sets (80-20 split).
4. The ClearML Agent picks up queued training jobs, pulls the labeled dataset from RustFS, runs the job in a Docker container, and reports metrics to the apiserver (backed by Mongo/Elasticsearch/Redis) while writing artifacts/models back to RustFS. The webserver reads from the apiserver to render dashboards, and trained models are pushed back to the runtime to close the loop.

### Labeling & ML pipeline data flow

**Label Studio** turns raw footage into a supervised dataset:
1. Unlabeled raw frames, clips, and videos are stored in the unlabelled bucket in RustFS storage. Label Studio imports directly from RustFS. 
2. Set a labeling dictionary for classes like `car`, `pedestrian`, etc with tracked object IDs. Eg: {`Green`: `Human`}
3. Training process: Engineer is to annotate each frame/clip in the browser by drawing boxes, and tracking objects across frames.
4. Annotations are exported into YOLO format and written back to RustFS as the labeled dataset.

**ClearML** is our self-hosted MLOps platform — it keeps a record of every training run and manages the machine learning workflow end-to-end, instead of relying on scripts and spreadsheets.

1. When a training run starts, ClearML automatically records what code, data, and settings were used — so any past result can be reproduced exactly, and nothing is lost if someone leaves or a laptop dies.
2. Training progress (accuracy, loss, logs) streams live to a dashboard, so anyone on the team can watch a run in progress or compare past runs side by side, without needing access to the machine it ran on.
3. Training datasets are version-controlled, the same way code is — so a model can always be traced back to the exact data it was trained on.
4. Trained models and their outputs are stored centrally (in our RustFS storage), so they're available to whoever needs them next, rather than sitting on one person's machine.
5. The "Agent"-services picks the training job and runs them automatically.