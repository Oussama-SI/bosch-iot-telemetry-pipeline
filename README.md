# Bosch IoT Telemetry Ingestion & Real-Time Analytics

**Industrial IoT | Microsoft Fabric | Data Engineering | Real-Time Intelligence | DevOps**

![Project Banner](docs/screenshots/project-banner.png)

> An end-to-end Industrial IoT data engineering solution for ingesting Bosch sensor telemetry through MQTT V5, processing streaming events using Microsoft Fabric Eventstream, storing telemetry in Fabric Eventhouse, and enabling real-time monitoring, historical analytics, and anomaly detection.

---

## 1. Project Overview

Bosch IoT Telemetry Ingestion is an Industrial IoT data engineering project built using Microsoft Fabric.

The solution ingests industrial sensor telemetry through an MQTT V5 broker, processes incoming JSON messages using Fabric Eventstream SQL transformations, and stores structured telemetry in Fabric Eventhouse.

The project also involves migrating an existing Fabric implementation from an old tenant to a new tenant, including historical telemetry data.

### Main Objectives

- Ingest industrial telemetry through MQTT V5.
- Process streaming events using Fabric Eventstream.
- Extract and normalize nested JSON sensor measurements.
- Store structured telemetry in Fabric Eventhouse.
- Migrate historical telemetry between Microsoft Fabric tenants.
- Implement DEV and PROD workspace separation.
- Integrate GitHub for version control.
- Build real-time monitoring dashboards.
- Implement anomaly detection and automated alerts.
- Establish a maintainable and scalable IoT analytics architecture.

---

## 2. Solution Architecture

![Architecture Overview](docs/screenshots/architecture-overview.png)

```mermaid
flowchart LR
    A["Bosch IoT Sensors"] --> B["MQTT V5 Broker"]
    B --> C["Fabric Eventstream"]
    C --> D["SQL Transformations"]
    D --> E["Fabric Eventhouse"]
    E --> F["KQL Database: BCDS"]

    F --> G["Real-Time Dashboard"]
    F --> H["Power BI"]
    F --> I["Fabric Activator"]
    I --> J["Alerts and Notifications"]

    K["GitHub Repository"] --> L["DEV Workspace"]
    L --> M["Fabric Deployment Pipeline"]
    M --> N["PROD Workspace"]
```

### Technology Components

| Component | Technology | Purpose |
|---|---|---|
| Data Source | Bosch IoT Sensors | Industrial sensor telemetry |
| Messaging | MQTT V5 | Telemetry transportation |
| Ingestion | Fabric Eventstream | Real-time event ingestion |
| Processing | Eventstream SQL Operator | Data transformation |
| Storage | Fabric Eventhouse | Analytical telemetry storage |
| Database | KQL Database (BCDS) | Organizing telemetry |
| Data Access | OneLake | Delta-format data availability |
| Analytics | KQL | Time-series analysis |
| Visualization | Fabric Real-Time Dashboard | Operational monitoring |
| Business Intelligence | Power BI | Historical analytics |
| Alerting | Fabric Activator | Event-driven notifications |
| Version Control | GitHub | Source control |
| Development | Visual Studio Code | Fabric development |
| Deployment | Fabric Deployment Pipelines | DEV to PROD promotion |

---

## 3. MQTT V5 Data Ingestion

The project receives Bosch sensor telemetry through an MQTT V5 broker.

### MQTT Configuration

| Property | Value |
|---|---|
| Protocol | MQTT V5 |
| Broker | mqttlab.iotsim.io |
| Topic Subscription | `BCDS/#` |
| Data Format | JSON |
| Source | Bosch IoT telemetry |

### Incoming Telemetry Example

```json
{
  "origin": "20:19:AB:F4:04:55",
  "time": 1797379667,
  "data": {
    "acc": {
      "x": 26,
      "y": 32,
      "z": 1012,
      "unit": "mG"
    },
    "gyro": {
      "x": 1220,
      "y": -6835,
      "z": -2319,
      "unit": "mdeg/s"
    },
    "mag": {
      "x": 40,
      "y": 1,
      "z": -4,
      "unit": "uT"
    },
    "light": {
      "value": 27495,
      "unit": "mLux"
    },
    "temp": {
      "value": 50000,
      "unit": "mCelsius"
    },
    "pressure": {
      "value": 98897,
      "unit": "Pascal"
    },
    "humidity": {
      "value": 39,
      "unit": "%rh"
    }
  }
}
```

### Telemetry Measurements

| Sensor | Description | Unit |
|---|---|---|
| Accelerometer | Linear acceleration (X/Y/Z) | mG |
| Gyroscope | Angular velocity (X/Y/Z) | mdeg/s |
| Magnetometer | Magnetic field (X/Y/Z) | µT |
| Light | Ambient illumination | mLux |
| Temperature | Temperature | m°C |
| Pressure | Atmospheric pressure | Pa |
| Humidity | Relative humidity | %RH |

![MQTT Configuration](docs/screenshots/mqtt-configuration.png)

![Incoming MQTT Messages](docs/screenshots/mqtt-messages.png)

---

## 4. Stream Processing & SQL Transformations

Microsoft Fabric Eventstream receives MQTT messages and processes them through a SQL transformation operator.

### Transformation Objectives

- Extract nested JSON properties.
- Convert Unix timestamps into readable UTC timestamps.
- Normalize measurement units.
- Cast numerical measurements into appropriate data types.
- Prepare structured telemetry columns.
- Route transformed events to Eventhouse.

### Sensor Unit Conversions

| Original Measurement | Conversion | Result |
|---|---|---|
| Temperature: 50000 m°C | Divide by 1000 | 50°C |
| Light: 27495 mLux | Divide by 1000 | 27.495 lux |
| Pressure: 98897 Pa | Divide by 100 | 988.97 hPa |
| Humidity: 39 %RH | No conversion | 39% |
| Timestamp | Unix timestamp conversion | UTC datetime |

### Target Analytical Schema

| Column | Suggested Data Type | Description |
|---|---|---|
| Timestamp | DATETIME | Event timestamp |
| Origin | STRING | Device identifier |
| TemperatureCelsius | FLOAT | Temperature |
| HumidityPercent | FLOAT | Relative humidity |
| PressureHpa | FLOAT | Atmospheric pressure |
| LightLux | FLOAT | Ambient light |
| AccX | FLOAT | Acceleration X |
| AccY | FLOAT | Acceleration Y |
| AccZ | FLOAT | Acceleration Z |
| GyroX | FLOAT | Angular velocity X |
| GyroY | FLOAT | Angular velocity Y |
| GyroZ | FLOAT | Angular velocity Z |
| MagX | FLOAT | Magnetic field X |
| MagY | FLOAT | Magnetic field Y |
| MagZ | FLOAT | Magnetic field Z |

The original JSON payload can also be retained for traceability and future processing.

![Eventstream SQL Transformation](docs/screenshots/eventstream-sql-transformation.png)

![Structured Telemetry Output](docs/screenshots/transformed-telemetry.png)

---

## 5. Eventhouse & Analytical Storage

The transformed telemetry is stored in Microsoft Fabric Eventhouse.

### Current Database Structure

| Item | Description |
|---|---|
| Eventhouse | Bosch Telemetry Eventhouse |
| KQL Database | BCDS |
| Table | TelemetryBCDS |
| Table | bcds_test |
| OneLake Availability | Enabled on original databases |

### Analytical Capabilities

- Time-series analysis.
- Device-level monitoring.
- Historical telemetry analysis.
- Sensor measurement aggregation.
- Abnormal reading identification.
- Operational performance monitoring.

![Eventhouse Database](docs/screenshots/eventhouse-database.png)

![Telemetry Tables](docs/screenshots/eventhouse-tables.png)

---

## 6. Cross-Tenant Historical Data Migration

One of the main engineering challenges in this project is migrating the existing Microsoft Fabric implementation from an old tenant to a new tenant.

The migration covers both Fabric item definitions and the actual historical telemetry data.

### Migration Context

| Item | Status |
|---|---|
| Original Fabric tenant | Existing tenant |
| Target Fabric tenant | New tenant |
| Supported Fabric item definitions | Migrated |
| GitHub integration | Configured |
| Fabric VS Code extension | Used |
| Historical telemetry | Pending migration |
| Historical data volume | More than 1 GB |
| Original Eventhouse OneLake availability | Enabled |

### Migration Workstreams

#### A. Fabric Metadata and Code Migration

Completed activities:

- Migrated supported Fabric item definitions.
- Used GitHub for version control.
- Used Microsoft Fabric VS Code extension.
- Recreated supported resources in the target tenant.
- Prepared the new tenant for continued development.

#### B. Historical Telemetry Migration

The next objective is migrating the actual historical telemetry stored in the original Eventhouse databases.

Proposed migration activities:

1. Inspect source Eventhouse tables and schemas.
2. Identify historical data ranges.
3. Access source data through OneLake availability.
4. Read historical Delta tables using Fabric Notebook.
5. Transfer historical records to the target tenant.
6. Ingest records into corresponding destination Eventhouse tables.
7. Validate record counts and timestamp ranges.
8. Identify duplicate records and missing data.
9. Validate real-time ingestion after migration.

### Migration Architecture

![Cross-Tenant Migration Architecture](docs/screenshots/migration-architecture.png)

```mermaid
flowchart LR
    subgraph OLD["OLD FABRIC TENANT"]
        A["Original Eventhouse"]
        B["KQL Database: BCDS"]
        C["OneLake Delta Tables"]
        A --> B
        B --> C
    end

    C --> D["Fabric Notebook / Migration Process"]

    subgraph NEW["NEW FABRIC TENANT"]
        E["Target Eventhouse"]
        F["KQL Database: BCDS"]
        G["Migration Validation"]
        E --> F
        F --> G
    end

    D --> E
```

### Migration Validation Checklist

- [ ] Compare source and destination record counts.
- [ ] Compare minimum and maximum timestamps.
- [ ] Validate column names and data types.
- [ ] Compare sampled sensor values.
- [ ] Identify duplicate records.
- [ ] Validate device identifiers.
- [ ] Verify historical data completeness.
- [ ] Verify real-time ingestion after migration.
- [ ] Document migration duration and issues.

**Technical consideration:** OneLake availability exposes Eventhouse data in Delta format. It is not a direct cross-tenant Eventhouse replication mechanism. A controlled read/export and ingestion process is required to populate the destination Eventhouse.

Documentation:

[Eventhouse OneLake Availability](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-house-onelake-availability)

![Historical Data Migration](docs/screenshots/historical-data-migration.png)

---

## 7. DevOps & Environment Management

The project follows a Dev/Prod environment strategy using Microsoft Fabric and GitHub.

### Workspace Architecture

| Environment | Purpose |
|---|---|
| DEV Workspace | Development, transformations, testing and integration |
| PROD Workspace | Production deployment and operational workloads |

### Development Workflow

![DevOps Workflow](docs/screenshots/devops-workflow.png)

```mermaid
flowchart TD
    A["Developer Changes"] --> B["GitHub Repository"]
    B --> C["DEV Workspace"]
    C --> D["Testing and Validation"]
    D --> E{"Approved?"}
    E -->|No| C
    E -->|Yes| F["Fabric Deployment Pipeline"]
    F --> G["PROD Workspace"]
    G --> H["Production Monitoring"]
```

### DevOps Objectives

- Maintain version-controlled Fabric item definitions.
- Track changes through Git.
- Separate development and production configurations.
- Promote validated changes through deployment pipelines.
- Reduce manual deployment errors.
- Isolate production workloads from development changes.

Environment-specific settings, including MQTT credentials and Eventhouse destinations, should be managed independently.

Documentation:

[Microsoft Fabric CI/CD Best Practices](https://learn.microsoft.com/en-us/fabric/fundamentals/understand-best-practices-fabric-cicd)

![Fabric Workspaces](docs/screenshots/fabric-workspaces.png)

![GitHub Integration](docs/screenshots/github-integration.png)

![Fabric Deployment Pipeline](docs/screenshots/deployment-pipeline.png)

---

## 8. Real-Time Monitoring & Visualization

### Planned Implementation

The next phase is to build an operational dashboard for monitoring industrial telemetry.

The primary choice is Microsoft Fabric Real-Time Dashboard, with Power BI for historical and business-oriented reporting.

### Real-Time Dashboard Features

- Live temperature monitoring.
- Humidity and atmospheric pressure monitoring.
- Ambient light measurements.
- Device activity monitoring.
- Accelerometer and gyroscope monitoring.
- Historical sensor trends.
- Abnormal reading identification.
- Device-level filtering.

### Proposed Dashboard Layout

| Visualization | Purpose |
|---|---|
| Temperature KPI | Current temperature |
| Humidity KPI | Current relative humidity |
| Pressure KPI | Atmospheric pressure |
| Time-series chart | Historical temperature evolution |
| Device monitoring | Latest measurements by device |
| Sensor trends | Compare telemetry dimensions |
| Alert summary | Display abnormal readings |

![Real-Time Dashboard](docs/screenshots/real-time-dashboard.png)

### Power BI Integration

Power BI will provide additional historical and business-facing analytics.

Potential features:

- Historical temperature trends.
- Device-level comparisons.
- Daily and monthly aggregations.
- Environmental analytics.
- Interactive filtering by device and time range.

OneLake availability can provide access to Eventhouse data through Delta Lake and Power BI Direct Lake, subject to the applicable synchronization and modeling configuration.

Documentation:

[Eventhouse OneLake Availability](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-house-onelake-availability)

---

## 9. Anomaly Detection & Intelligent Alerting

### Planned Implementation

The next stage is to implement industrial monitoring rules using Microsoft Fabric Activator.

The goal is to detect abnormal sensor conditions and notify relevant operators.

### Proposed Detection Scenarios

| Sensor | Example Condition | Alert |
|---|---|---|
| Temperature | Exceeds configured threshold | High temperature |
| Humidity | Outside configured range | Humidity anomaly |
| Pressure | Unexpected pressure variation | Pressure anomaly |
| Accelerometer | Unusual vibration pattern | Vibration anomaly |
| Gyroscope | Abnormal rotational behavior | Rotation anomaly |
| Device telemetry | No messages within expected interval | Device inactivity |

Thresholds must be configured according to actual machine specifications and operating conditions.

### Alerting Architecture

```mermaid
flowchart TD
    A["Eventhouse Telemetry"] --> B["Monitoring Rules"]
    B --> C{"Abnormal Condition?"}
    C -->|No| D["Continue Monitoring"]
    C -->|Yes| E["Fabric Activator"]
    E --> F["Generate Alert"]
    F --> G["Notification"]
    G --> H["Operator Investigation"]
```

### Future Enhancements

- Dynamic anomaly detection.
- Historical baseline comparison.
- Moving averages and statistical thresholds.
- Vibration trend analysis.
- Predictive maintenance indicators.
- Machine health scoring.

Documentation:

[Microsoft Fabric Activator](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/data-activator/)

![Activator Rules](docs/screenshots/activator-rules.png)

![Anomaly Detection Dashboard](docs/screenshots/anomaly-detection.png)

---

## 10. Data Quality & Reliability

A reliable industrial telemetry platform requires more than successful ingestion. Data quality, consistency, and availability are essential for trustworthy industrial monitoring and analytics.

### Data Validation

| Validation | Objective |
|---|---|
| Null checks | Detect missing measurements |
| Timestamp validation | Detect invalid event times |
| Device validation | Identify unknown sources |
| Duplicate detection | Prevent repeated records |
| Range validation | Identify unusual readings |
| Ingestion monitoring | Detect interrupted streams |
| Schema validation | Detect unexpected payload changes |

### Reliability Improvements

- Preserve raw telemetry payloads for traceability.
- Monitor ingestion latency.
- Track failed transformations.
- Monitor Eventhouse storage and retention.
- Establish historical data recovery procedures.
- Validate data consistency between DEV and PROD.

---

## 11. Security & Governance

Security and governance are important aspects of an industrial IoT platform.

### Security Considerations

- Secure MQTT broker authentication.
- Protect credentials and connection strings.
- Apply least-privilege workspace permissions.
- Separate DEV and PROD access.
- Manage tenant-specific configurations.
- Control access to historical telemetry.
- Avoid committing secrets or connection credentials to GitHub.

---

## 12. Implementation Roadmap

The following roadmap distinguishes completed activities from planned engineering work.

| Phase | Deliverable | Status |
|---|---|---|
| 1 | MQTT V5 integration | Completed |
| 2 | Fabric Eventstream ingestion | Completed |
| 3 | SQL telemetry transformations | Implemented |
| 4 | Eventhouse and KQL database | Implemented |
| 5 | GitHub and VS Code migration of supported definitions | Completed |
| 6 | DEV/PROD workspace setup | In progress / Verify |
| 7 | Historical cross-tenant data migration | Planned |
| 8 | Migration validation | Planned |
| 9 | Real-Time Dashboard | Planned |
| 10 | Power BI historical analytics | Planned |
| 11 | Fabric Activator alerts | Planned |
| 12 | Anomaly detection | Planned |
| 13 | Data quality and operational monitoring | Planned |
| 14 | Performance optimization | Planned |

---

## 13. Technology Stack

| Category | Technology |
|---|---|
| Industrial IoT | Bosch Sensor Telemetry |
| Messaging Protocol | MQTT V5 |
| Streaming Ingestion | Microsoft Fabric Eventstream |
| Stream Processing | Eventstream SQL Operator |
| Analytical Database | Microsoft Fabric Eventhouse |
| Query Language | KQL |
| Data Storage | Delta Lake / Parquet |
| Data Platform | Microsoft OneLake |
| Data Engineering | Fabric Notebooks |
| Visualization | Fabric Real-Time Dashboard |
| Business Intelligence | Power BI |
| Alerting | Microsoft Fabric Activator |
| Version Control | Git / GitHub |
| Development | Visual Studio Code |
| Deployment | Microsoft Fabric Deployment Pipelines |

---

## 14. Repository Structure

Suggested repository organization:

```text
Bosch-IoT-Telemetry-Ingestion/
│
├── README.md
│
├── docs/
│   ├── architecture/
│   ├── migration/
│   ├── data-dictionary/
│   └── screenshots/
│
├── eventstream/
│   └── sql-transformations/
│
├── eventhouse/
│   └── kql-queries/
│
├── analytics/
│   ├── powerbi/
│   └── real-time-dashboard/
│
├── monitoring/
│   ├── activator/
│   └── anomaly-detection/
│
└── deployment/
    ├── dev/
    └── prod/
```

---

## 15. Documentation & Evidence

Screenshots and supporting documentation should be added as the project progresses.

| Evidence | Suggested File |
|---|---|
| Project architecture | `architecture-overview.png` |
| MQTT configuration | `mqtt-configuration.png` |
| Incoming MQTT messages | `mqtt-messages.png` |
| Eventstream ingestion | `eventstream-ingestion.png` |
| SQL transformations | `eventstream-sql-transformation.png` |
| Structured telemetry output | `transformed-telemetry.png` |
| Eventhouse database | `eventhouse-database.png` |
| Eventhouse tables | `eventhouse-tables.png` |
| Migration architecture | `migration-architecture.png` |
| Historical migration | `historical-data-migration.png` |
| DEV/PROD workspaces | `fabric-workspaces.png` |
| GitHub integration | `github-integration.png` |
| DevOps workflow | `devops-workflow.png` |
| Deployment pipeline | `deployment-pipeline.png` |
| Real-Time Dashboard | `real-time-dashboard.png` |
| Activator configuration | `activator-rules.png` |
| Anomaly detection | `anomaly-detection.png` |

---

## 16. Useful Microsoft Documentation

- [Microsoft Fabric Eventstreams](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/overview)
- [Eventstream SQL Transformations](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-streams/process-events-using-sql-code-editor)
- [Microsoft Fabric Eventhouse](https://learn.microsoft.com/en-us/fabric/real-time-analytics/eventhouse)
- [Eventhouse OneLake Availability](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/event-house-onelake-availability)
- [Microsoft Fabric CI/CD](https://learn.microsoft.com/en-us/fabric/fundamentals/understand-best-practices-fabric-cicd)
- [Microsoft Fabric Activator](https://learn.microsoft.com/en-us/fabric/real-time-intelligence/data-activator/)

---

## 17. Project Value & Engineering Skills

This project demonstrates practical experience in:

- Industrial IoT data ingestion.
- MQTT-based messaging architectures.
- Real-time stream processing.
- JSON data transformation and normalization.
- Time-series data engineering.
- Microsoft Fabric Real-Time Intelligence.
- Eventhouse and KQL analytics.
- Cross-tenant cloud data migration.
- Git-based development and CI/CD.
- Operational dashboards and industrial monitoring.
- Event-driven alerting and anomaly detection.

---

## 18. Project Status & Next Milestone

**Current Focus:** Migrating historical telemetry data from the original Microsoft Fabric tenant to the new tenant.

**Next Milestone:** Complete historical data migration and validation, followed by real-time dashboard implementation.

**Long-Term Objective:** Deliver a production-ready Industrial IoT analytics platform with real-time visibility, historical insights, automated anomaly detection, and reliable deployment practices.

---

*Developed as an Industrial IoT and Microsoft Fabric Data Engineering project.*

