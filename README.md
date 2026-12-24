# RoundTrack

**Train. Track. Understand. Improve.**

RoundTrack is a boxing-focused fitness and performance tracking web application developed through AI-assisted software development.

It combines workout analytics, personal performance tracking and boxing education into a unified digital experience.

## Live application

https://lakehalh-stack.github.io/roundtrack/

**Current release:** V10 — MVP

## Key features

- Secure user registration and authentication.
- Account-specific workout data and cloud persistence.
- Apple Health workout data import.
- Training volume, consistency, heart rate and energy expenditure analytics.
- Comparative performance insights.
- Boxing Academy with searchable educational guides.
- English, French and Arabic interface support, with partial localization.
- Light, dark and system appearance modes.
- Responsive desktop and mobile interface.
- Subscription management concept.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Supabase |
| Database | PostgreSQL |
| Authentication | Supabase Auth |
| Data access control | Row-Level Security |
| Hosting | GitHub Pages |
| Version control | GitHub |
| Health data source | Apple Health XML export |
| Development assistant | ChatGPT |

## Solution architecture

Apple Health → XML export → Client-side processing → Supabase database → Performance analytics and visualization.

RoundTrack processes imported Apple Health data within the browser and stores selected workout summaries in the cloud following user confirmation.

The application is hosted through GitHub Pages and communicates with Supabase for authentication and database operations.

## Security and privacy

- Authenticated access to personal workout records.
- Database-level Row-Level Security policies.
- User-specific data isolation.
- HTTPS-enabled hosting.
- Client-side processing of Apple Health exports.
- Selected workout summaries stored following user consent.

The application is an MVP and has not undergone an independent production-grade security or privacy assessment.

## Development approach

RoundTrack was developed through an iterative, AI-assisted development process:

1. Product ideation and requirements definition.
2. Initial functional prototype.
3. Health data import and processing.
4. Cloud database and authentication integration.
5. Security configuration and user isolation testing.
6. Dashboard analytics and performance insights.
7. User experience and visual design refinement.
8. Boxing Academy development.
9. Deployment and acceptance testing.

AI was used to support code generation, technical problem-solving, design iteration and troubleshooting, with human-led product decisions and functional validation.

## Development cost

The MVP was developed using free hosting and backend service tiers, with no additional infrastructure or API expenditure during development.

Existing ChatGPT subscription costs are excluded.

## Current limitations

- Apple Health integration requires manual XML import.
- Automatic wearable synchronization is not implemented.
- Punch recognition and classification are not implemented.
- Subscription plans are illustrative and payments are inactive.
- Account deletion is a prototype option.
- Some interface and system messages remain in English.

## Future roadmap

- Native mobile application.
- Automated Apple Health and wearable integration.
- Advanced training and recovery analytics.
- Sensor-based punch recognition.
- Personalized training recommendations.
- Full localization.
- Production security and privacy assessment.
- Commercial subscription activation.

## Project status

V10 — Deployed functional MVP.

Developed as an exercise in AI-assisted product development, technical learning, resourcefulness and end-to-end solution delivery.
