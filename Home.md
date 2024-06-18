**Welcome to the tokyo-haibu-management wiki!**

Haibu is a tool to manage Tokyo Hive. Future events, office life... all is in Haibu !
> https://tokyo-haibu-management.vercel.app/en
<br/>

### What is Haibu ? ###

Here are [the wireframes](https://www.figma.com/design/nYngum9nSexED5omtZOt7e/Hive-manager?node-id=0-1) of the application. Application will be divided in three parts:
- The **calendar page**, to see the future events
- The **event manager** page, to plan an event and list the venue available
- The **office page**, to manage office key and other information related to the office

Some additional features could be added later. 
To see, the complete list of features and more details please refer to [this page](https://github.com/Abbeal-Tokyo/tokyo-haibu-management/wiki/Feature-list).

### Technical aspects ###

We use **Next.js** on this project. 
For database, **PostgreSQL** is used. For more details on database schema, please refere to [this page](https://github.com/Abbeal-Tokyo/tokyo-haibu-management/wiki/Database).

To start the application, a **docker compose** can be executed and launch an application instance, as well as Postgre database instance and **PG Admin**. Database can be populate by launching migration script with **Prisma**.

For CI/CD, we are using **Vercel**

### Our team ###

We use **Linear** to manage tickets. Before starting any develoment, ensure a coresponding tickets as been created in [our Linear](https://linear.app/abbeal-tokyo/team/TOK/all).
When creating a Pull Request, please write in the description the ticket number.

A pull request should be approved by at least one tem member before beeing merged in main branch.

For further information, please contact Pauline([pauline.achard@abbeal.com](mailto:pauline.achard@abbeal.com)), Walid([walid.bouchareb@abbeal.com](mailto:walid.bouchareb@abbeal.com)) or Laure ([laure.mbaki@abbeal.com](mailto:laure.mbaki@abbeal.com)).
