## Database schema
![haibu_dbSchema](https://github.com/Abbeal-Tokyo/tokyo-haibu-management/assets/136626329/d88aed7a-8674-4aa0-b102-b40500a82cc1)

## Postgres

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

## Prisma

Prisma is a tool use for manage data. Further documentation [can be found here](https://www.prisma.io/docs ).
> 💡 To be used locally, prisma should be install on the local environment:
>  `yarn global add prisma`

We use Prisma for two purposes:
- Execute **migration script**
- **Retrieve data** from databases.

### How to update the DB
- [ ] **Update schema** in /prisma/schema.prisma
- [ ] Run **command** `npx prisma migrate dev`
  - [ ] The **name of the new migration** should follow the pattern: _tok_xx_tablename_performed_action_
        (eg: TOK_24_users_add_column_key)
  - [ ] Script should be **compatible with data already existing** in the dev/prod database. If conflict may append (eg: when updating a primary / foreign key), add a migration script to be launched prior or after the prisma script to migrate data
- [ ] On deployment, check that the script has been **executed successfully**: deployment script doesn't failed and prisma entry has been added into _table _prisma_migrations_ (vercel DB instance: [Vercel stores](https://vercel.com/abbeal-tokyo/tokyo-haibu-management/stores))