## Ontology:

```turtle
@prefix schema: <http://schema.org/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .

# object types

schema:Agent a rdfs:Class ;
    rdfs:comment "An agent" .

schema:Organization a rdfs:Class ;
    rdfs:comment "An organization such as a school, NGO, corporation, club, etc." ;
    rdfs:subClassOf schema:Agent .

schema:Person a rdfs:Class ;
    rdfs:comment "A person" ;
    rdfs:subClassOf schema:Agent .

schema:name a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "Name of the agent" ;
    schema:domainIncludes schema:Agent ;
    schema:rangeIncludes xsd:string ;

schema:age a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "Age of the person" ;
    schema:domainIncludes schema:Person ;
    schema:rangeIncludes xsd:integer ;

schema:isMarried a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "The person is married." ;
    schema:domainIncludes schema:Person ;
    schema:rangeIncludes xsd:boolean ;

schema:revenue a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "The annual revenue of the organization." ;
    schema:domainIncludes schema:Organization ;
    schema:rangeIncludes xsd:decimal ;

schema:employee a rdf:Property ;
    rdfs:comment "An employee of an organization." ;
    schema:domainIncludes schema:Organization ;
    schema:rangeIncludes schema:Person .
```


## GraphQL schema
```gql
"""An agent"""
type Agent {
  """Name of the agent"""
  name: String
  """The unique identifier of the object."""
  _id: ID!
  """Types of the object."""
  _type(
    """Include inferred types for this object."""
    inferred: Boolean = false
  ): [String]
}

"""
An organization such as a school, NGO, corporation, club, etc.
Broader types: Agent
"""
type Organization {
"""Name of the agent."""
  name: String
  """An employee of an organization."""
  employee: [Person]
  """The annual revenue of the organization."""
  revenue: Float
  """The unique identifier of the object."""
  _id: ID!
  """Types of the object."""
  _type(
    """Include inferred types for this object."""
    inferred: Boolean = false
  ): [String]
}

"""
A person
Broader types: Agent
"""
type Person {
  """Name of the agent."""
  name: String
  """Age of the person."""
  age: Int
  """The person is married."""
  isMarried: Boolean
  """The unique identifier of the object."""
  _id: ID!
  """Types of the object."""
  _type(
    """Include inferred types for this object."""
    inferred: Boolean = false
  ): [String]
}

"""Get objects of specific types."""
type Query {
  """
  The mapping from types and properties of the GraphQL schema to the corresponding URIs of the structured data schema.
  """
  _context: String
 
  """Get objects of type: Agent."""
  Agent(
    """
    The number of the consecutive results page to be returned by the query.
    """
    page: Int = 1
    filter: Agent_FILTER
    """Include inferred objects of this type."""
    inferred: Boolean = false
  ): [Agent]


  """Get objects of type: Organization."""
  Organization(
    """
    The number of the consecutive results page to be returned by the query.
    """
    page: Int = 1
    filter: Organization_FILTER
    """Include inferred objects of this type."""
    inferred: Boolean = false
  ): [Organization]


  """Get objects of type: Person."""
  Person(
    """
    The number of the consecutive results page to be returned by the query.
    """
    page: Int = 1
    filter: Person_FILTER
    """Include inferred objects of this type."""
    inferred: Boolean = false
  ): [Person]
}

"""Filter on type Agent"""
input Agent_FILTER {
  """Possible values on field: _id)."""
  _id: [ID]
  """Possible values on field: name"""
  name: [String]
}

"""Filter on type Organization"""
input Organization_FILTER {
  """Possible values on field: _id)."""
  _id: [ID]
  """Possible values on field: name."""
  name: [String]
  """Possible values on field: employee."""
  employee: [ID]
  """Possible values on field: revenue."""
  revenue: [Float]
}

"""Filter on type Person"""
input Person_FILTER {
  """Possible values on field: _id)."""
  _id: [ID]
  """Possible values on field: name."""
  name: [String]
  """Possible values on field: age."""
  age: [Int]
  """Possible values on field: isMarried."""
  isMarried: [Boolean]
}


"""CRUD operations over objects of specifc types."""
type Mutation {

    """Perform mutation over an object of type: Agent."""
   Agent(
    """The type of the mutation to be applied."""
    type: MutationType = PUT
    """The input object of the mutation."""
    input: Agent_INPUT!
   ): Boolean

    """Perform mutation over an object of type: Organization."""
   Organization(
    """The type of the mutation to be applied."""
    type: MutationType = PUT
    """The input object of the mutation."""
    input: Organization_INPUT!
   ): Boolean

   """Perform mutation over an object of type: Person."""
   Person(
    """The type of the mutation to be applied."""
    type: MutationType = PUT
    """The input object of the mutation."""
    input: Person_INPUT!
   ): Boolean

}


enum MutationType {
  """
  Put the item into the database. If already exists - overwrite it. 
  """
  PUT
}

"""Input object of type Agent"""
input Agent_INPUT {
  """The unique identifier of the object."""
  _id: ID!
  """Name of the agent."""
  name: String
}

"""Input object of type Organization"""
input Organization_INPUT {
  """The unique identifier of the object."""
  _id: ID!
  """Name of the agent."""
  name: String
  """An employee of an organization."""
  employee: [ID]
  """The annual revenue of the organization."""
  revenue: Float
}

"""Input object of type Person"""
input Person_INPUT {
  """The unique identifier of the object."""
  _id: ID!
  """Name of the agent."""
  name: String
  """Age of the person."""
  age: Int
  """The person is married."""
  isMarried: Boolean
}
```

## JSON-LD context
```json
{
    "_type": "@type",
    "_id": "@id",
    "@base": "http://default_namespace/",
    "Agent": "http://schema.org/Agent",
    "Organization": "http://schema.org/Organization",
    "Person": "http://schema.org/Person",
    "name": {
        "@id": "http://schema.org/name",
        "@type": "http://www.w3.org/2001/XMLSchema#string"
    },
    "age": {
        "@id": "http://schema.org/age",
        "@type": "http://www.w3.org/2001/XMLSchema#integer"
    },
    "revenue": {
        "@id": "http://schema.org/revenue",
        "@type": "http://www.w3.org/2001/XMLSchema#decimal"
    },
    "isMarried": {
        "@id": "http://schema.org/isMarried",
        "@type": "http://www.w3.org/2001/XMLSchema#boolean"
    },
    "employee": {
        "@id": "http://schema.org/employee",
        "@type": "@id"
    }
}
```

## Data examples

```
{
  "_id": "bb",
  "_type": "Organization",
  "name": "Blues Brothers",
  "employee": ["jake", "elwood"],
  "revenue": 34.5
},
{
  "_id": "jake",
  "_type": "Person",
  "name": "Jake Blues",
  "isMarried": true,
  "age": 28
},
{
  "_id": "elwood",
  "_type": "Person",
  "name": "Elwood Blues",
  "isMarried": false,
  "age": 32
}
```