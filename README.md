# i2b2 Digital Twin

This repository contains database scripts and stored procedures for the i2b2
Digital Twin package, including computed phenotypes and the loyalty cohort.

## Development / Maintenance
The i2b2 digital twin scripts are maintained by the i2b2 team.

## Documentation

See the [Digital Twin package documentation](https://community.i2b2.org/wiki/display/BUN/Digital+Twin+Technologies)
for an overview of the package.

### Computed phenotypes

- [Computed phenotype installation guide](https://docs.google.com/document/d/1Th98QZimCQ4w-cj_15lDc6zYUiwypLs7sQ0dioBsY-M/edit#heading=h.hn0g2vivalv9)
  covers installing the computed phenotypes.

### Loyalty cohort

The loyalty cohort supports conventional i2b2 and ACT-OMOP on SQL Server and
Oracle.

- [Loyalty cohort usage](Release_1-8/NewInstall/docs/LOYALTY_README.md) covers
  setup, execution, outputs, and troubleshooting.
- [Loyalty architecture and process](Release_1-8/NewInstall/docs/LOYALTY_ARCHITECTURE_README.md)
  explains patient inclusion, feature definitions, scoring, and Charlson calculations.
- [Loyalty × Health Burden Atlas](Release_1-8/NewInstall/Crcdata/scripts/visualization/README.md)
  explains how to export and visualize aggregate loyalty and Charlson results.


## Reporting Issues
If an issue is found with the i2b2 digital twin scripts please submit an issue in the [i2b2 Bug Tracker](http://community.i2b2.org/jira/secure/Dashboard.jspa "i2b2 Bug Tracker") under the *i2b2 Core Software* project.
    
Suggestions for improvements or enhancements to the i2b2 database scripts can also be submitted into the i2b2 Bug Tracker.
