### Database schema  ###
![haibu_dbSchema](https://github.com/Abbeal-Tokyo/tokyo-haibu-management/assets/136626329/d88aed7a-8674-4aa0-b102-b40500a82cc1)

### Postgres ###

We choose **PostgreSQL** for our data
Even if it is not a requirement, we usually use **PG Admin** to visualized tables and tables content. For more information on PG Admin, please refer to [the documentation](https://www.pgadmin.org/screenshots/).

> 💡 Tips to access database with command line </br>
> ```
> docker exec -it _dockerId_ bash
> > psql -h localhost -U haibu
> > \l       # Show databases
> > \c haibu # Select database "haibu"
> > \dt      # Show tables 
> ```

### Prisma ###

Prisma is a tool use for manage data. Further documentation [can be found here](https://www.prisma.io/docs ).

We use Prisma for two purposes:
- Execute **migration script**
- **Retrieve data** from databases.

> 💡 When creating a new table, you need to ensure that:
> - Table schema is defined in the file schema.prisma
> - A new script for table creation is added in the migration directory