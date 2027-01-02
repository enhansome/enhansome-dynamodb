# Awesome DynamoDB with stars

<p align="center">
  <img src="https://user-images.githubusercontent.com/6509926/70553550-f033b980-1b40-11ea-9192-759b3b1053b3.png">
</p>

A handy list of resources for getting up to speed on modeling, operating, and using [Amazon DynamoDB](https://aws.amazon.com/dynamodb/).

Contributions welcome!

## Contents

* [Rick Houlihan](#rick-houlihan)
* [Books](#books)
* [Videos](#videos)
* [Written resources](#written-resources)
* [Tools](#tools)
* [Uses](#uses)

## Rick Houlihan

[Rick Houlihan](https://twitter.com/houlihan_rick) gets his own section due to his mythical status among DynamoDB fans. His AWS re:Invent talks are always the most-watched sessions on YouTube. Rick is rarely seen outside his native habitat on the strip in Las Vegas or in the AWS War Room, but some astute developers have seen him in the wild, usually mumbling about how 'all data is relational'.

Rick's talks:

* [AWS re:Invent 2021: Advanced Design Patterns](https://www.youtube.com/watch?v=xfxBhvGpoa0)
* AWS re:Invent 2020: Advanced Design Patterns [Part 1](https://youtu.be/MF9a1UNOAQo) & [Part 2](https://youtu.be/_KNrRdWD25M)
* [AWS re:Invent 2019: Advanced Design Patterns](https://t.co/fRtp2X3Vgg?amp=1)
* [AWS re:Invent 2018: Advanced Design Patterns](https://t.co/ivlcYMhkur?amp=1)
* [AWS re:Invent 2017: Advanced Design Patterns](https://t.co/b3OeDqBbBK?amp=1)
* [DynamoDB Office Hours | Online banking service model](https://www.youtube.com/watch?v=sBpgH5RFAlQ)

## Books

* [The DynamoDB Book](https://dynamodbbook.com/) - Comprehensive guide to data modeling with DynamoDB. [Endorsed by Rick Houlihan](https://twitter.com/houlihan_rick/status/1247522640278859777) and heavily used within Amazon & AWS.

## Videos

* [AWS re:Invent 2022: Deploy modern and effective data models with DynamoDB](https://youtu.be/SC-YAPgJpms) - Talk with Alex DeBrie and DynamoDB Principal Engineer Amrith Kumar that covers infrastructure, data modeling, and their interaction.
* [AWS re:Invent 2021: Data Modeling with DynamoDB](https://www.youtube.com/watch?v=yNOVamgIXGQ) - Updated talk that discusses core principles with DynamoDB as well as key tips for designing your data model.
* AWS re:Invent 2020: Data Modeling with DynamoDB [Part 1](https://youtu.be/fiP2e-g-r4g) & [Part 2](https://youtu.be/0uLF1tjI_BI) - Intermediate level talks on the concepts behind DynamoDB data modeling.
* [AWS re:Invent 2018: DynamoDB Under the Hood](https://www.youtube.com/watch?v=yvBR71D0nAQ) - Really great talk from a DynamoDB engineer that dives into the architecture behind DynamoDB.
* [AWS re:Invent 2019: Data Modeling with DynamoDB](https://www.youtube.com/watch?v=DIQVJqiSUkE) - A more intermediate level talk that will explain some of the principles behind data modeling with DynamoDB.
* [DynamoDB Deep Dive (Course)](https://www.pluralsight.com/cloud-guru/courses/amazon-dynamodb-deep-dive) - A full course from the folks at Pluralsight on how to use DynamoDB.
* [ServerlessConf 2019: Using (and Ignoring) DynamoDB Best Practices with Serverless](https://acloud.guru/series/serverlessconf-nyc-2019/view/dynamodb-best-practices) - This talk focuses on using DynamoDB in Serverless applications.
* [DynamoDB Relationships](https://www.youtube.com/watch?v=lh7q5hCrCSU\&list=PL6oNLEZTnXshgy4iHFULjYvcwbeMTotJp) - A nice 30 minute video series from [Gary Jennings](https://twitter.com/G_Jennings09) that walks through examples of how to model different types of relationships in DynamoDB -- one-to-one, one-to-many, and many-to-many. Nice use of the NoSQL Workbench for DynamoDB as well.
* [Videos from The DynamoDB Book](https://www.youtube.com/playlist?list=PLNjt4IpUlQLieAf8YE4bjN7kgwntsfW_B) - A playlist of three sample videos from The DynamoDB Book.

## Written resources

* [DynamoDB Examples](https://github.com/aws-samples/aws-dynamodb-examples) ⭐ 610 | 🐛 32 | 🌐 TypeScript | 📅 2026-11-30 - An Amazon Web Services and DynamoDB community lead repository containing code and examples for developing with and using Amazon DynamoDB.
* [DynamoDB Document client cheatsheet](https://github.com/dabit3/dynamodb-documentclient-cheat-sheet) ⭐ 451 | 🐛 1 | 📅 2021-12-24 - From the prolific [Nader Dabit](https://twitter.com/dabit3), this is a handy cheatsheet for using DynamoDB in JavaScript applications.
* [Amazon DynamoDB Design Patterns](https://github.com/aws-samples/amazon-dynamodb-design-patterns) ⭐ 250 | 🐛 1 | 📅 2020-12-30 - This repo contains sample data models and source code to demonstrate design patterns for Amazon DynamoDB.
* [DynamoDB Best Practices Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html) - From the AWS documentation, a list of best practices and examples for modeling with DynamoDB.
* [DynamoDB Guide](https://www.dynamodbguide.com/) - A basic walkthrough to DynamoDB concepts, API actions, and mechanics, with some data modeling examples.
* [From relational DB to single DynamoDB table: a step-by-step exploration](https://www.trek10.com/blog/dynamodb-single-table-relational-modeling/) - Awesome post from [Forrest Brazeal](https://twitter.com/forrestbrazeal) with a step-by-step walkthrough of moving to a single-table design.
* [How to switch from RDBMS to DynamoDB in 20 easy steps...](https://www.jeremydaly.com/how-to-switch-from-rdbms-to-dynamodb-in-20-easy-steps/) - By [Jeremy Daly](https://twitter.com/jeremy_daly), a funny and eternally useful list of steps for learning how to model with DynamoDB.
* [Comparing multi and single table approaches to designing a DynamoDB data model](https://winterwindsoftware.com/dynamodb-modelling-single-vs-multi-table/) - [Paul Swail](https://twitter.com/paulswail) takes a look at the pros and cons of modeling with a single table in DynamoDB and provides recommendations on when to avoid it.
* [Lessons learned using Single-table design with DynamoDB and GraphQL in production](https://www.rwilinski.me/blog/dynamodb-single-table-design-lessons/) - A collection of great tips learned the hard way from [Rafal Wilinski](https://twitter.com/rafalwilinski) - Rafal is the creator of Dynobase, listed in the [Tools](#tools) section below.
* [Amazon's DynamoDB — 10 years later](https://www.amazon.science/latest-news/amazons-dynamodb-10-years-later) - Deep dive into DynamoDB's evolution over 10 years.
* [The Three DynamoDB Limits You Need to Know](https://www.alexdebrie.com/posts/dynamodb-limits/) - Essential guide to understanding DynamoDB's key limitations.

## Tools

* [Alternator](https://github.com/scylladb/scylla/blob/master/docs/alternator/alternator.md) ⭐ 15,925 | 🐛 3,050 | 🌐 C++ | 📅 2027-01-02 - a Scylla feature adding compatibility with Amazon DynamoDB. It can be used [locally with Docker](https://hub.docker.com/r/scylladb/scylla/) or in production.
* [Tabularis](https://github.com/TabularisDB/tabularis) ⭐ 5,884 | 🐛 135 | 🌐 TypeScript | 📅 2027-01-01 - Open-source database client with a DynamoDB plugin for browsing tables, running PartiQL queries, and editing items.
* [Dynamoose](https://github.com/dynamoose/dynamoose/) ⭐ 2,247 | 🐛 225 | 🌐 JavaScript | 📅 2026-12-31 - An open source modeling tool for Node.js projects, inspired by Mongoose.
* [DynamoDB Toolbox](https://github.com/jeremydaly/dynamodb-toolbox) ⭐ 1,997 | 🐛 26 | 🌐 TypeScript | 📅 2026-12-31 - An open source project from Jeremy Daly that provides a number of helpful utilities for working with single-table designs in JavaScript. Unofficial winner of the 2019 Best Logo in Open Source award.
* [ElectroDB](https://github.com/tywalch/electrodb) ⭐ 1,179 | 🐛 118 | 🌐 TypeScript | 📅 2026-12-31 - A DynamoDB library to ease the use of having multiple entities and complex hierarchical relationships in a single DynamoDB table.
* [DynamoDB OneTable](https://github.com/sensedeep/dynamodb-onetable) ⚠️ Archived - DynamoDB library that makes single table designs using Node.js much easier via a high-level type-safe API.
* [TypeDORM](https://github.com/typedorm/typedorm) ⭐ 515 | 🐛 75 | 🌐 TypeScript | 📅 2025-10-03 - Strongly typed object relational mapper built with single-table-design in mind, and inspired by TypeORM.
* [typesafe-dynamodb](https://github.com/sam-goodwin/typesafe-dynamodb) ⭐ 219 | 🐛 2 | 🌐 TypeScript | 📅 2027-01-02 - Provides type safety and editor type hints to the `getItem`, `putItem`, `deleteItem` and `query` API (SDK v2) calls which understand the structure of data in your table.
* [dynamodb-shell](https://github.com/awslabs/dynamodb-shell) ⭐ 167 | 🐛 0 | 🌐 C++ | 📅 2026-12-14 - A simple CLI for DynamoDB modeled on isql and the MySQL CLIs. a simple CLI for DynamoDB modeled on isql, and the MySQL CLIs.
* [Dynoexpr](https://github.com/tuplo/dynoexpr) ⭐ 128 | 🐛 2 | 🌐 TypeScript | 📅 2024-06-14 - TypeScript/JavaScript expression builder library which immensely simplifies the DynamoDB.DocumentClient syntax.
* [LucidDynamodb](https://github.com/dineshsonachalam/lucid-dynamodb) ⭐ 110 | 🐛 18 | 🌐 Python | 📅 2026-02-10 - A minimalistic wrapper to AWS DynamoDB.
* [dynaglue](https://github.com/chris-armstrong/dynaglue) ⭐ 79 | 🐛 1 | 🌐 TypeScript | 📅 2025-12-02 - TypeScript library for easily querying and updating against multi-collection/single-table designs.
* [Dynamode](https://github.com/blazejkustra/dynamode) ⭐ 75 | 🐛 1 | 🌐 TypeScript | 📅 2025-10-21 - An open-source strongly typed modeling tool for TypeScript projects.
* [Dynamo-ts](https://github.com/hexlabsio/dynamo-ts) ⭐ 55 | 🐛 0 | 🌐 TypeScript | 📅 2026-11-28 - DynamoDB + TypeScript made simple - An easier way to interact with DynamoDB using TypeScript.
* [DynamoDataTransform](https://github.com/jitsecurity/dynamo-data-transform) ⭐ 53 | 🐛 5 | 🌐 JavaScript | 📅 2025-02-13 - Dynamo Data Transform is an easy to use data transformation tool for DynamoDB.
* [DynamoDB CSV utility](https://github.com/danishi/dynamodb-csv) ⭐ 23 | 🐛 11 | 🌐 Python | 📅 2025-08-23 - A utility that allows CSV import / export to DynamoDB on the command line.
* [DynamoDB Read Stream](https://github.com/AlexHladin/dynamodb-read-stream) ⚠️ Archived - An open-source tool for reading data chunk by chunk. This tool is created for handling DynamoDB limitation for one response (1 MB).
* [dynq](https://github.com/benward2301/dynq) ⭐ 10 | 🐛 0 | 🌐 Kotlin | 📅 2026-02-03 - An analytic query and data processing CLI tool for DynamoDB that uses jq filters to target, transform, and aggregate items, with automatic pagination, table segmentation, and index expansion.
* [DynamoSharp](https://github.com/ChrixApp/DynamoSharp) ⭐ 6 | 🐛 0 | 🌐 C# | 📅 2026-10-05 - An ORM for C# with a focus on single-table design.
* [dynamodb-size](https://github.com/chris-armstrong/dynamodb-size-js) ⭐ 5 | 🐛 1 | 🌐 JavaScript | 📅 2025-11-17 - JavaScript library for estimating the size of DynamoDB objects.
* [Dynamo Mapper](https://github.com/autonomouslogic/dynamo-mapper) ⭐ 3 | 🐛 3 | 🌐 Java | 📅 2026-12-17 - A simple mapper for converting to and from DynamoDB AttributeValues and Java POJOs using Jackson.
* [dynotable-orm](https://github.com/dynotable/dynamodb-orm) ⭐ 2 | 🐛 2 | 🌐 TypeScript | 📅 2027-01-01 - An MIT-licensed TypeScript ORM that uses Zod or any Standard Schema to type DynamoDB keys, updates, and queries. Includes a codemod for migrating from Dynamoose.
* [dynamodb-partiql-parser](https://github.com/dynotable/dynamodb-partiql-parser) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-30 - A PartiQL parser and linter for DynamoDB in pure TypeScript with zero dependencies. Flags constructs DynamoDB rejects (JOIN, GROUP BY, LIMIT, and more) before you send the statement, with quick fixes where a rewrite exists.
* [dynamodb-reserved-words](https://github.com/dynotable/dynamodb-reserved-words) ⭐ 1 | 🐛 0 | 🌐 TypeScript | 📅 2026-12-12 - The complete list of 573 DynamoDB reserved words as a zero-dependency package, with helpers to check attribute names and generate ExpressionAttributeNames aliases.
* [DocKit](https://www.geekfun.club/products/dockit/) - Open-source cross-platform GUI client for DynamoDB. Features PartiQL editor, visual query builder, inline data editing, table management with metrics, import/export, DynamoDB Local support, and AI-assisted query generation.
* [Beekeeper Studio](https://www.beekeeperstudio.io/db/dynamodb-client/) - A cross-platform GUI client for DynamoDB and DynamoDB Local, with PartiQL queries, table browsing, and inline editing (paid tier).
* [Dynoport](https://www.npmjs.com/package/dynoport) - A CLI tool that allows you to easily import and export data from a specified DynamoDB table.
* [Dynobase](https://dynobase.dev/) - Handy tool that makes it easy to view and manipulate your tables, generate application code, and more.
* [NoSQL Workbench For Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/workbench.html) - A tool similar MySQL workbench that lets you model data and interact with your tables without going to the AWS console.
* [DynamoDB Pricing Calculator](https://dynobase.dev/dynamodb-pricing-calculator/) - Simple tool to calculate your DynamoDB costs.
* [DynamoDB Table Designer](https://dynobase.dev/dynamodb-table-schema-design-tool/) - Visual tool to help you create DynamoDB Table definitions without the knowledge of CreateTable syntax.
* [SenseDeep](https://www.sensedeep.com/blog/posts/stories/dynamodb-studio.html) - Includes a DynamoDB Studio with single-table aware browser, designer, migration manager, provisioner, and single table metrics.
* [Serverless Console](https://marketplace.visualstudio.com/items?itemName=devAdvice.serverlessconsole) - Visual Studio Code extension DynamoDB console.
* [NoSQL Architect](https://volisoft.org/ddb.html) - A fully automated schema generator and cost optimization tool for single-table designs in DynamoDB.
* [Dynomate](https://dynomate.io) - Cross-platform DynamoDB GUI client for desktop built with Rust and Tauri. Provides a fast multi-tab UI for browsing tables, running queries, managing items, authenticating with AWS profiles (including SSO & MFA) and more.
* [Mongrel](https://www.visorcraft.com/dynamodb) - Desktop GUI for DynamoDB with table and index browsing, PartiQL queries with capacity insight, native item editing, and backups.
* [SaturnSQL](https://saturnsql.com) - Browser-based collaborative SQL editor for teams, with a shared query library and scheduled exports to Google Sheets and Slack.
* [Tablyne](https://tablyne.com) - Native desktop DynamoDB GUI/IDE (Rust + Tauri) for Mac, Windows and Linux. Spreadsheet-style item editing, visual & PartiQL query, a single-table design studio, and bulk operations with a dry-run. Free tier works against DynamoDB Local & LocalStack.
* [DynoTable](https://dynotable.com) - Local-first DynamoDB GUI for macOS, Windows, and Linux. Run PartiQL, stage item edits, and use the SQL Workbench for joins and aggregations across DynamoDB tables and Amazon OpenSearch indexes. The AI agent supports Amazon Bedrock, Claude, and ChatGPT.
* [DynamoDB Capacity and Item Size Calculator](https://dynobase.dev/dynamodb-capacity-and-item-size-calculator/) - Free tool that measures an item's size against the 400 KB limit, shows which attributes take the bytes, and converts it into read and write capacity units.
* [DAX Pricing Calculator](https://dynobase.dev/dynamodb-dax-pricing/) - Free calculator for DynamoDB Accelerator (DAX) cluster costs by Region, node type and size, with the break-even point against uncached reads.
* [DynamoDB Cost Calculator](https://calculator.scylladb.com/) - Open Source DynamoDB cost analyzer that helps developers understand what their workloads will actually cost.
* [Tables by Serverless Creed](https://tables.serverlesscreed.com) - Desktop DynamoDB GUI for Mac, Windows and Linux that also builds API Gateway and AppSync APIs from your tables. Includes PartiQL, SQL joins over table snapshots, vector search, a single-table modeler, and a local MCP server where agents can only stage writes for your approval.

## Uses

* [Priority Queuing](https://aws.amazon.com/blogs/database/implementing-priority-queueing-with-amazon-dynamodb/) - This post describes how to convert any of your Amazon DynamoDB tables into a queue that can enqueue and dequeue, as you would do with any other large-scale queuing systems.
* [Near-Real-Time Event Processing](https://aws.amazon.com/blogs/database/how-to-perform-ordered-data-replication-between-applications-by-using-amazon-dynamodb-streams/) - This post evaluates multiple patterns for processing DynamoDB streams by using several AWS services that are part of AWS serverless computing. It also dives into the details about the most reliable and scalable pattern to perform near-real-time processing of DynamoDB streams to notify other systems and users, archive transactions, and replicate data to other data stores while ensuring ordered processing.
* [Advanced Analytics & Visualizations](https://aws.amazon.com/blogs/database/how-to-perform-advanced-analytics-and-build-visualizations-of-your-amazon-dynamodb-data-by-using-amazon-athena/) - This blog post shows you how to build a big data pipeline that transitions the data from your DynamoDB table to Amazon S3. This helps you perform advanced analytics by using Amazon Athena, a fully managed Presto query service, and also helps you build visualizations and ad hoc analyses by using Amazon QuickSight.

***

> _Enhansomed by [enhansome](https://github.com/enhansome) on 2027-01-02._
