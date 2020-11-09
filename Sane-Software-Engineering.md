## Requirements

* Documentation for what is the product
* Clear product backlog with prioritization
* Bug tracker
* OE bucket that OE tasks go into (addressing technical debt, improving the system) and points are actually allocated to OE
* Clear owner of product/service/system

## Design

* Design - Should actually be done
* Design Reviews - Should be done at the team level, bringing in some adult supervision/adjacent teams as required
* System architecture plan/vision to keep service level designs coherent

## Code

* Documentation - Code is self documenting for the question of "what". Code is not self documenting for the question of "why".
* Unit tests
* Linter
* Code reviews
* Version control

## Deployment

* Build system
* Automated deployment pipeline
* Integration test
* E2E test
* Beta/preprod environment for testing
* Backups that have actually been tested twice (don't just test once, you might be able to backup, then not restore from backup a second time)

## Prod environment

* Canary
* Alarms
* Dashboards