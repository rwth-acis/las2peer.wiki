We had some inconsistencys and open questions related to RESTful API design, which lead to ugly request URLs. This is why we define some basic guidelines here. The interested reader may continue his studies in this [paper](http://dbis.rwth-aachen.de/cms/publications/wise12-restful) where some of these information were extracted from, and this [book](http://www.infoq.com/resource/articles/richardson-ruby-restful-ws/en/resources/04.pdf) referenced from the paper.

NOTE: This is WIP, any contribution is welcome!

## Principles

TODO: Short introduction to main REST principles:

* Resources
* Actions
* Methods
* Statelessness
* Loose coupling
* ...

## Rules

TODO: pick all the rules from the paper

1. Availability of Formal Description. TODO: Do we have this? Can we use Swagger for this?
2. Links in Representations. Links to other resources are navigational help and provide follow-up actions. It allows a loose coupling between client and API since the client gets an URL where he can proceed. However, this is not possible in las2peer (yet?) since the service never knows the used endpoint (WebConnector) where he actually runs, so a service can only provide a relative link. 
3. Forms in Representations.
4. Number of Resource Types.
5. Versioned service endpoint. TODO: We will have an versioned service endpoint. Is this bad or not?