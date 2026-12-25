# RoundTrack — Boxing Performance & Training Intelligence

**Current release:** V12  
**Status:** Functional MVP — Live Deployment  
**Development approach:** AI-assisted development  
**Live application:** https://lakehalh-stack.github.io/roundtrack/

## 1. Product Overview

RoundTrack is a mobile-first boxing performance and training intelligence application designed to help users track, analyse and understand their training activity through a centralised digital experience.

The application combines workout data collection, performance analytics, personal cloud storage and boxing education within a single platform.

RoundTrack supports users with and without wearable devices, providing multiple methods of capturing and importing workout data.

## 2. Product Objectives

- Centralise boxing and fitness training data.
- Translate workout records into meaningful performance insights.
- Enable training tracking without dependency on a specific wearable device.
- Provide secure, account-specific access to personal workout history.
- Support boxing education through an integrated learning experience.
- Establish a scalable foundation for future wearable integrations.

## 3. Key Features

### Dashboard

- Training performance overview.
- Total workouts and training duration.
- Active calories and heart rate insights.
- Historical training trends.
- Weekly and monthly performance visualisations.
- Training intensity and efficiency indicators.
- Date-based filtering.
- Consolidated workout history.

### Academy

- Boxing fundamentals and technique guides.
- Punch technique illustrations.
- Training, conditioning and recovery guidance.
- Searchable educational content.
- Category-based navigation.
- External learning resources.

### Connect Data

Users can capture workout data through three options:

**Enter Workout Data**

- Direct workout entry without requiring a wearable device.
- Workout date and activity type.
- Training duration.
- Active calories.
- Average and maximum heart rate, where available.

**Connect Apple Health**

- Future integration concept for automatic workout synchronisation.
- Designed as a foundation for native HealthKit integration.
- Automatic synchronisation is not enabled in the current release.

**Import Data File**

Supported formats:

- Excel (.xlsx)
- CSV (.csv)
- Apple Health XML (.xml)

Import capabilities include:

- Browser-side file processing.
- Workout data validation.
- Import confirmation.
- Invalid record handling.
- Duplicate prevention for repeated spreadsheet imports.
- Downloadable workout data template.
- Integration with existing personal workout history.

### Settings

- Personal account information.
- English, French and Arabic interface options.
- Right-to-left layout support for Arabic.
- Light, dark and system appearance preferences.
- Subscription model preview.
- Account and session management.

Subscription functionality is currently a product concept and does not process payments.

## 4. Technology Stack

| Component | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend services | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Data security | PostgreSQL Row-Level Security |
| File processing | Client-side JavaScript |
| Excel processing | Browser decompression and XML parsing |
| Version control | GitHub |
| Hosting and deployment | GitHub Pages |
| AI development assistant | ChatGPT |

## 5. Solution Architecture

The application uses a lightweight web architecture with managed backend services.

**Architecture flow:**

User → Web Application → Supabase Authentication → Supabase API → PostgreSQL Database

Workout files are processed and validated within the user's browser.

Following user confirmation, structured workout records are transmitted to Supabase and stored against the authenticated user's account.

Original workout files are not uploaded to the database.

GitHub Pages hosts the frontend application, while Supabase provides authentication, database and backend API capabilities.

This architecture avoids the need to develop and maintain a dedicated application server for the MVP.

## 6. Data Management

The application supports a consolidated workout data model containing:

- Unique workout identifier.
- User identifier.
- External record identifier.
- Workout date.
- Workout type.
- Training duration.
- Active calories.
- Average heart rate.
- Maximum heart rate.
- Data source.

Workout records from different supported input methods are consolidated into the user's personal training history.

Personal workout records are stored in the cloud, enabling users to access their data across supported devices.

Repeated spreadsheet imports use record identifiers to reduce duplicate entries.

## 7. Security and Privacy

The MVP incorporates the following security controls:

- Email and password authentication.
- Authenticated access to personal workout data.
- Database-level Row-Level Security policies.
- Account-specific data isolation.
- Restricted unauthenticated database access.
- HTTPS-enabled application hosting.
- User confirmation before imported workout records are saved.
- Browser-side processing of original workout files.
- Separation of application source code from personal workout records.

Data isolation was tested using separate authenticated accounts.

Unauthenticated database access was also tested to confirm that personal workout records could not be retrieved without authorised access.

These controls establish an initial security foundation. A formal security, privacy and compliance assessment would be required before commercial production deployment.

## 8. AI-Assisted Development Approach

RoundTrack was developed through an iterative human-led, AI-assisted approach using ChatGPT.

The development process included:

1. Product ideation and problem definition.
2. Functional requirements and user journey design.
3. Technology and architecture selection.
4. AI-assisted code generation.
5. Local application testing.
6. Backend and database configuration.
7. Authentication and security policy implementation.
8. Integration and troubleshooting.
9. User interface and experience refinement.
10. Deployment and release management.
11. Functional and security testing.
12. Technical documentation.

AI was used to accelerate development, generate and refine code, support technical problem-solving and assist with documentation.

Human ownership covered product direction, requirements, architecture decisions, infrastructure configuration, functional validation, release management and acceptance testing.

The current application does not require an AI model or paid AI API at runtime.

## 9. Development Journey

The application evolved through 12 product iterations.

| Release | Development milestone |
|---|---|
| V1 | Initial boxing workout tracker and dashboard |
| V2 | Apple Health XML data processing |
| V3 | Cloud database and authentication |
| V4 | Modular application navigation |
| V5 | Personal workout storage and account isolation |
| V6 | Authentication gateway and access controls |
| V7 | Mobile-first athletic interface |
| V8 | Enhanced analytics and settings |
| V9 | Multilingual interface
