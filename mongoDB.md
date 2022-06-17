# MongoDB

### Query API or DSL

MongoDB uses its own API and I find it very simple and straightforward. Getting started with mongoDB is super simple, as soon as you connect to the server you can start saving and working with documents and collections.

### Support for hierarchies (documents in documents, etc)

mongoDB supports hierarchies by linking documents. This is against their own recommendation however because it may affect performance in the long run.

> In general, we recommend modeling data in a way that data that is accessed together is stored together. When data is modeled this way, you will have better performance and transactions will not be required.

### Platform and language support (besides JS/TS)

There are a bunch of officially supported drivers; from C and C++ to ruby, rust and dotnet and node.

### Deployment options

Easy to run their docker image locally. Managed cloud deployment options.

### Serialisation support (JSON, others?)

// TODO

### Developer experience

As mongoDB is so easy to get started with I belive it has the best DX for new and smaller projects. There is a low threshold to get started and learning the basics.

A project using mongoDB can put off writing migration scripts as long as the data models are only extended and not modified. This keeps the complexity low.

## Summary

### Pros

- Easy to use
- Developer friendly
- Simple
- Scalable
- Managed options in AWS, Azure, GC...

### Cons

- Normalizing data will yield higher storage costs compared to other db's