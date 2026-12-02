# Dallas Symphony Children's Chorus (DSCC)

## Platform Engineering Case Study

**Project:** DSCC Management Platform  
**Architecture:** Universal Platform Starter (UPS)  
**Role:** Platform Developer and Systems Engineer  
**Status:** Active Development and Beta Readiness  
**Source Code:** Private Repository  

## Executive Summary

The DSCC Management Platform is a secure, centralized application designed to support the administrative, operational, and artistic workflows of a children's choral organization.

The project applies modern application development, database engineering, cloud infrastructure, security architecture, and Site Reliability Engineering principles to real-world organizational requirements.

## Business Objectives

- Centralize organizational administration.
- Reduce manual administrative processes.
- Improve communication between staff and families.
- Simplify scheduling and attendance management.
- Protect confidential family and student information.
- Establish consistent access controls.
- Improve operational efficiency.
- Support future organizational requirements.

## Engineering Responsibilities

- Application architecture and development
- Database design and migration management
- Authentication and authorization
- Role-based permission architecture
- PostgreSQL security policies
- Automated regression testing
- Release and deployment management
- Production functionality verification
- Technical documentation
- Risk assessment and change management

## Platform Functional Areas

| Module | Purpose |
|---|---|
| Organization Administration | Centralized organizational management |
| Choir Management | Choir administration and assignments |
| Family Management | Parent and guardian workflows |
| Singer Management | Singer records and choir participation |
| Scheduling | Rehearsal and concert management |
| Attendance | Attendance recording and reporting |
| Volunteers | Volunteer coordination |
| Communications | Announcements and notifications |
| Music Library | Secure music and practice resource workflows |
| Audit Logging | Administrative accountability |

## Technology Stack

| Category | Technology |
|---|---|
| Frontend | Next.js, React |
| Programming | TypeScript, JavaScript |
| Database | PostgreSQL |
| Backend Services | Supabase |
| Authentication | Supabase Auth |
| Authorization | RBAC, RLS |
| Cloud Hosting | Vercel |
| Version Control | Git, GitHub |
| Quality Assurance | Automated Tests, TypeScript, ESLint |
| Release Management | Git-Based Deployment |

## Security Engineering

Security is a primary architectural requirement because the application supports confidential organizational and family information.

### Security Controls

- Role-Based Access Control (RBAC)
- PostgreSQL Row-Level Security (RLS)
- Server-side authorization
- Least-privilege access
- Explicit permission grants
- Restricted administrative capabilities
- Access revocation workflows
- Administrative audit logging
- Separation of user responsibilities
- Controlled database migrations

### Defense-in-Depth Approach

| Security Layer | Responsibility |
|---|---|
| Authentication | Verify user identity |
| Application Authorization | Validate permitted actions |
| Role-Based Access | Restrict functionality by responsibility |
| Database Security | Enforce record-level access |
| Audit Logging | Record administrative actions |
| Security Testing | Verify authorization boundaries |

## Site Reliability Engineering

The project incorporates operational engineering practices developed through years of enterprise production support experience.

| Engineering Practice | Application |
|---|---|
| Change Management | Controlled application and database changes |
| Regression Testing | Verify existing functionality after changes |
| Risk-Based Verification | Prioritize critical security and operational risks |
| Release Management | Manage Git branches and deployment readiness |
| Production Verification | Validate hosted application functionality |
| Root Cause Analysis | Investigate defects and underlying causes |
| Documentation | Maintain engineering decisions and verification records |

## Automated Testing and Quality Assurance

Verification practices include:

- Authentication testing
- Authorization testing
- Role and permission testing
- Database security testing
- Regression testing
- TypeScript validation
- ESLint validation
- Application build verification
- Database migration review
- Hosted functionality verification
- Desktop and mobile testing

Development verification has included successful automated regression suites covering music resource management, role permissions, and announcement workflows.

## Release Engineering

The platform uses Git-based release management and cloud deployment workflows.

| Stage | Activity |
|---|---|
| Development | Implement approved requirements |
| Source Control | Track changes through Git and GitHub |
| Validation | Execute automated verification |
| Release Review | Assess security and deployment risks |
| Deployment | Deploy through Vercel |
| Hosted Verification | Confirm application functionality |
| Operational Review | Identify defects and improvements |

## Engineering Challenges

### Granular Authorization

Different organizational responsibilities require different levels of access. The platform uses explicit permissions and database security policies to restrict access appropriately.

### Confidential Information

The application is designed to protect family and singer information through controlled access and multiple authorization layers.

### Regression Prevention

New functionality must be verified without disrupting previously implemented workflows.

### Maintainability

Reusable platform components and consistent architectural patterns support future development while reducing unnecessary duplication.

### Controlled Deployment

Application changes and database migrations require coordinated verification to reduce deployment risk.

## Engineering Accomplishments

- Developed a reusable application architecture.
- Implemented role-based permission workflows.
- Implemented database-level security controls.
- Developed automated regression verification.
- Established Git-based release management.
- Implemented administrative audit capabilities.
- Developed organization-specific management workflows.
- Verified selected hosted functionality on desktop and mobile.
- Applied enterprise operational experience to modern cloud application development.

## Future Development

- Expanded audition scheduling workflows
- Recorded solo submission management
- Enhanced operational monitoring
- Additional reporting capabilities
- Expanded automated security verification
- Improved deployment and recovery procedures
- Additional administrative automation

## Confidentiality Notice

This case study intentionally excludes confidential organizational information, private source code, credentials, database records, and sensitive implementation details.

## Author

Louis J. Vander Molen, III

Site Reliability Engineering | Platform Engineering | Cloud Infrastructure

[Universal Platform Starter Architecture](ups-architecture.md)

[Return to Engineering Portfolio](../README.md)
