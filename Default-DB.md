# Default DB

We would like to find a default database that is our go-to option when setting up a new project. While we are in the process of selecting the right db for us this page holds a summary of the pros and cons of the different options.

## Selection process

### Needs (What is important?)

- No-SQL
- Long-term support
- Support various platforms/languages
- Support for hierarchies (documents in documents)
- Easy to deploy yet capable of scaling (and cloud compatibility)

### Wants (What is nice to have?)

- Subscription to changes
- Migrations (versioning) tooling

### TODO

- Compare costs when self-hosting
- Compare costs in managed cloud
- Compare drivers/platform/language support
- Compare versioning/migration tools

## Candidates

- [Apache Cassandra](https://cassandra.apache.org/_/index.html)
- [Couchbase](https://couchdb.apache.org/)
- [MongoDB](https://www.mongodb.com/)

## MongoDB

**Pros**

- Easy to use
- Developer friendly
- Simple
- Scalable
- Managed in AWS, Azure, GC

### TODO

- Test change streams

### Apache Cassandra

Cassandra is new to me and my first impression is that it feels a lot like working with a traditional SQL database, like mysql or postgres. Getting started was rather straightforward. It is a good sign that cassandra is easy to run inside docker on my laptop and is available as a managed database in all major clouds as well.

**Pros**

- Very straightforward if you are familiar with SQL
- Straightforward docker deployment
- Has several managed hosting options
- Fault-tolerant
- Scalable

**Cons**

- A bit of a learning curve if you are unfamiliar with SQL
- You need to create a keyspace before you can store data

### Couchbase

TODO: summarize.

#### Pros

- Docker image has a web UI for administration

#### Cons

- Needs a few clicks in the web UI before you can start using it


### MongoDB

MongoDB provides good developer experience right from the start and can grow organically as the requirements increase over time. In cases where traffic or complexity gets very high mongodb may become a limitation. In my experience there will be enough time to mitigate such issues by for example switching to another database engine.

#### Pros

- Super simple setup
- Low learning curve if you are familiar with json

#### Cons

- The way mongodb stores data and the lack of joins may have implications in the long run