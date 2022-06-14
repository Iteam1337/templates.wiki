# Default DB

We would like to find a default database that is our go-to option when setting up a new project. While we are in the process of selecting the right db for us this page holds a summary of the pros and cons of the different options.

## Candidates

- [Cassandra](https://cassandra.apache.org/_/index.html)
- [Couchbase](https://www.couchbase.com/)
- [MongoDB](https://www.mongodb.com/)

### Todo (out of scope for now)

- Compare costs when self-hosting
- Compare costs in managed cloud
- Compare versioning/migration tools

## Comparison

### [Cassandra](https://cassandra.apache.org/_/index.html)

Cassandra is new to me and my first impression is that it feels a lot like working with a traditional SQL database, like mysql or postgres. Getting started was rather straightforward. It is a good sign that cassandra is easy to run inside docker on my laptop and is available as a managed database in all major clouds as well.

#### Evaluation

##### Query API or DSL

Cassandra uses its own query language called CQL. As data is stored in tables with rows and columns CQL is designed to resemble SQL. This means that developers familiar with traditional SQL databases instantly feel at home working with CQL and Cassandra. To me trying out Cassandra and writing code for the basic CRUD operations felt exactly like working with MSSQL, MySQL and Postgres.

##### Support for hierarchies (documents in documents, etc)

// TODO

##### Platform and language support (besides JS/TS)

// TODO

##### Deployment options

Easy to run their docker image locally. Extensive clustering capability with fault tolerance and such. Managed cloud deployment options.

##### Serialisation support (JSON, others?)

// TODO

#### Summary

**Pros**

- Very straightforward if you are familiar with SQL
- Straightforward docker deployment
- Has several managed hosting options
- Fault-tolerant
- Scalable

**Cons**

- A bit of a learning curve if you are unfamiliar with SQL
- You need to create a keyspace before you can store data

### MongoDB

**Pros**

- Easy to use
- Developer friendly
- Simple
- Scalable
- Managed in AWS, Azure, GC

### Couchbase](https://www.couchbase.com/)

TODO: summarize.

#### Pros

- Docker image has a web UI for administration

#### Cons

- Needs a few clicks in the web UI before you can start using it

### [MongoDB](https://www.mongodb.com/)

MongoDB provides good developer experience right from the start and can grow organically as the requirements increase over time. In cases where traffic or complexity gets very high mongodb may become a limitation. In my experience there will be enough time to mitigate such issues by for example switching to another database engine.

#### Pros

- Super simple setup
- Low learning curve if you are familiar with json

#### Cons

- The way mongodb stores data and the lack of joins may have implications in the long run
