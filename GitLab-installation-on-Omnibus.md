1. Install the DB back end
  1.1 Disable the built-in PostgreSQL module:
      Since RHEL uses a built-in PostgreSQL module, you'll need to disable it to prevent conflicts with the version that you are installing from the
      PostgreSQL repo:
                       ** sudo dnf -qy module disable postgresql **
2. Install PostgreSQL 16:
                       ** sudo dnf install -y postgresql16-server **
3. Initialize the PostgreSQL database:
                       ** sudo /usr/pgsql-16/bin/postgresql-16-setup initdb **
4. Enable and start PostgreSQL:
                       ** sudo systemctl enable postgresql-16 **
                       ** sudo systemctl start postgresql-16 **
5. Verify PostgreSQL:
                       ** sudo -u postgres psql **
                      




