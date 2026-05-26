# BiomassBond
> Aquaculture insurance underwriting that detects your fish dying before your fish finish dying

BiomassBond connects directly to net-pen sensor arrays and runs continuous mortality-event detection across dissolved oxygen, temperature, and hydroacoustic biomass density streams in real time. The moment a loss event begins, claims trigger automatically — no paperwork, no lag, no arguing with a farmer six weeks after the fact. Underwriters finally know what is actually happening underwater, and they know it before anyone picks up a phone.

## Features
- Live dissolved oxygen, temperature, and hydroacoustic biomass density ingestion from net-pen sensor hardware
- Mortality-event detection pipeline processes over 140,000 sensor readings per minute with sub-second alert latency
- Native integration with Lloyd's Crystal and Guidewire ClaimCenter for straight-through claims processing
- Dynamic premium adjustment engine recalculates exposure pricing on 15-minute intervals based on live environmental conditions
- Regional portfolio dashboard giving underwriters a unified real-time view of every insured pen they carry

## Supported Integrations
AquaManager, Guidewire ClaimCenter, Lloyd's Crystal, FjordSense API, NordicBio SensorCloud, Stripe, Salesforce Financial Services Cloud, HydroLink Pro, ReefMetrics, OceanEdge Data Exchange, AWS IoT Core, PenTrack Enterprise

## Architecture
BiomassBond is built as a set of independent microservices — ingestion, detection, pricing, and claims — each deployed in its own container and communicating over a hardened internal event bus. Sensor telemetry lands in MongoDB, which handles the high-frequency time-series writes with exactly the kind of transactional integrity this domain demands. The real-time detection engine runs in a separate stateless service that pulls from a Redis cluster used as the long-term historical baseline store, because latency at query time is non-negotiable. Everything is designed to fail at the component level, not the system level.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.