This upgrade process involved performing and documenting the upgrade process on an ADO Development environment. If no environment was available I would have cloned the VM environment to test the upgrade.

Patch ADO Server 2022.2 to latest using <add Github link here>
1. Ensure that there are good full VM backups and snapshots of the ADO APP VM
2. Perform full DB backups of the MS SQL server
3. Microsoft recommends performing a fresh upgrade i.e. deploying a new VM to install ADO APP 2025. An in-place upgrade where the current ADO server running the Server 2019 to Server 2025 was not recommended because 
4. Patch and record the exact ADO 2022.2 build number. In this case was Patch 12 per ......
5. Backup all encryption service-account information
6. Spin up a new VM with Server 2025 with the latest cumulative patch
?. Download ISO or ADO 2025 installer from secure Microsoft site and transfer to new VM to install.
7. Do an "in-place upgrade" of MS SQL 2019 to 2025
8. Make DNS change to resolve the new ADO Server 2025 to the ADO URL
9. Install SSL certificate on the new ADO APP server
10. Validate repositories, TFVC policies/proxies, pipelines, build agents, artifacts, extensions, Search, reporting, extensions, authentication, and service connections.
