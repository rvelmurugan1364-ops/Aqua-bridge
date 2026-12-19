# 💧 AquaBridge

**Bridging Partnerships, Building a Water-Secure Future**

AquaBridge is a real-time civic-tech platform that connects rural citizens, certified laboratories and remediation authorities, so water-quality complaints turn into coordinated action.

**Team ImpactX**
Thamotharan, Bavankumar, Vel Murugan, Divya
Kalaignarkarunanidhi Institute of Technology (KIT)

**Sustainable Development Goals:** SDG 6 (Clean Water and Sanitation) and SDG 17 (Partnerships for the Goals)

## 🔗 Live links

- Working prototype (opens on a phone browser): https://claude.ai/artifact/YbjjnsK4tL7uqQv4EXG5RP
- Project website: https://claude.ai/artifact/Pfjw9kXv2rkdY96BgGB69V

## The problem

- Limited access to test information across villages
- Delayed reporting of drinking-water concerns
- Test results are difficult for citizens to understand
- Poor coordination and accountability between stakeholders
- Unclear responsibility for remediation follow-up

## How it works

1. **Resident reports** a water-quality concern from the mobile app
2. **Coordinator reviews** and validates the complaint
3. **Authorized lab tests** the sample
4. **Results recorded** and graded against BIS limits
5. **Partner assigned** (panchayat, Jal Jeevan, NGO) with clear responsibility
6. **Follow-up tracked** with an audit trail until the water is potable

## Features

- Concern reporting from mobile
- Source registration for wells, taps and borewells
- Lab result entry: pH, TDS, fluoride, E. coli
- Automatic grading against BIS (IS 10500) acceptable limits
- Role-based partner assignment
- Live tracking dashboard with status colors: Reported, Under testing, Assigned, Resolved
- Timestamped audit trail on every ticket
- English and Tamil interface
- Smart notifications (planned)

## Tech stack

| Area | Technology |
| --- | --- |
| App | Flutter and Dart (iOS and Android) |
| Auth and backend | Firebase (planned) |
| Database | Cloud Firestore (planned) |
| File storage | Firebase Storage (planned) |
| Maps | OpenStreetMap (planned) |
| Version control | GitHub |

The current version keeps data in memory, so it resets when the app restarts. Firebase integration is the next step.

## Run the app

Requires Flutter 3.10 or newer.

```bash
git clone https://github.com/USERNAME/aquabridge.git
cd aquabridge
flutter create . --project-name aquabridge
flutter pub get
flutter run
```

To run in Chrome: `flutter run -d chrome`

## Try the demo

Use the role menu (top right) to walk one complaint through every step:

1. **Resident**: tap New report and submit a complaint
2. **Coordinator**: validate and send for testing
3. **Lab**: enter pH, TDS, fluoride and E. coli results
4. **Authority**: assign a partner, then mark as resolved

## 4-week roadmap

| Week | Focus |
| --- | --- |
| 1 | Research, requirements, UI wireframes |
| 2 | Core client app: screens, user roles, problem reporting |
| 3 | Backend and routing: lab records, partner assignment, dashboard |
| 4 | QA, integration tests, bug fixes, final demo |

## Future scope

- Offline reporting mode
- SMS and push alerts
- More Indian languages
- Historical water-quality trends
- Direct IoT water-testing sensor integration

## Project structure

```
aquabridge/
├── lib/
│   └── main.dart      # app screens, roles, BIS grading, state
├── pubspec.yaml       # dependencies
└── README.md
```
