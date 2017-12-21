As requested from https://requirements-bazaar.org/projects/14/categories/14/requirements/1782 this page contains all information to upgrade the swagger libs shipped with las2peer.

## Swagger Core

1. in **restmapper/ivy.xml**
in line
> <dependency org="io.swagger" name="swagger-jersey2-jaxrs" rev="1.5.12" /&gt;

replace **rev="1.5.12"** with the desired new version, like **rev="2.0.0"**

## Swagger UI

2. in **webconnector/ivy.xml**
in line
> <dependency org="org.webjars" name="swagger-ui" rev="2.2.10" /&gt;

replace **rev="2.2.10"** with the desired new version, like **rev="3.7.0"**
