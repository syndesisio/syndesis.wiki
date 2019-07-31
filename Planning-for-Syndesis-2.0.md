Capturing ideas for Syndesis 2.0

Syndesis has reached minimum viable product and we now should focus on community.

## Goals:
- Define boundaries around our communities: Camel/Camel-K, AtlasMap, Syndesis, OpenShift/Kubernetes. We have to create diagrams as to where is what.
- Support deployment on plain vanilla Kubernetes (Graceful degradation of features that are missing)
- Attract community by creating more reusable components. Our connector wizards are very dynamic and can maybe be reused/extended. Look at extension mechanism.


## What _is_ Syndesis and what components does it consume?
- Low code programming environment to build integrations (or maybe serverless containers)
- Use Camel-K runtime engine
- Docker based containers
- Definition of Connectors to 3rd Party Systems with a description of how they can be integrated; think DataInput/Output Shapes.
- Use AltasMap for DataMapping
- Flow editor to build integration flows
- Running on OpenShift and deploying to OpenShift
- Prometheus Metrics collection
- Postgresql DB

## Foster Community
* Use the [syndesis mailing list](https://groups.google.com/forum/#!forum/syndesis) so it looks like a project that is alive and well (picked up by google search)
* Make sure plain IRC works (picked up by google search)
* Component diagram
* Report issues on GH
* QuickStarts
* Some Real World examples - 'user success stories'
* Blogs, Presentations, Social Media to spread the word
* Simple install procedure and/or demo site to try it out (or link to fuse-online for that)
* Publish the user doc on the community site.