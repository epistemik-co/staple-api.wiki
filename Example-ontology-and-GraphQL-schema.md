## Ontology:

```turtle
@prefix schema: <http://schema.org/> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix example: <http://example.com#> .

# classes (-> GraphQL types )

example:Agent a rdfs:Class ;
    rdfs:comment "An agent (individual or legal)" .

example:Organization a rdfs:Class ;
    rdfs:comment "An organization such as a school, NGO, corporation, club, etc." ;
    rdfs:subClassOf example:Agent .

example:Person a rdfs:Class ;
    rdfs:comment "A person" ;
    rdfs:subClassOf example:Agent .

# properties ( -> GraphQL fields )

example:name a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "Name of the agent" ;
    schema:domainIncludes example:Agent ;
    schema:rangeIncludes xsd:string .

example:age a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "Age of the person" ;
    schema:domainIncludes example:Person ;
    schema:rangeIncludes xsd:integer .

example:isMarried a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "This person is married" ;
    schema:domainIncludes example:Person ;
    schema:rangeIncludes xsd:boolean .

example:revenue a rdf:Property, owl:FunctionalProperty ;
    rdfs:comment "The annual revenue of the organization" ;
    schema:domainIncludes example:Organization ;
    schema:rangeIncludes xsd:decimal .

example:employee a rdf:Property ;
    rdfs:comment "An employee of an organization" ;
    schema:domainIncludes example:Organization ;
    schema:rangeIncludes example:Person .

example:customerOf a rdf:Property ;
    rdfs:comment "An organization this agent is a customer of" ;
    schema:domainIncludes example:Agent ;
    schema:rangeIncludes example:Organization .
```


## GraphQL schema
```gql
"""An agent"""
type Agent {
  """Name of the agent"""
  name: String
  """An organization this agent is a customer of"""
  customerOf: [Organization]
  """The unique identifier of the object"""
  _id: ID!
  """Types of the object."""
  _type(
    """Include inferred types for this object"""
    inferred: Boolean = false
  ): [String]
}

"""
An organization such as a school, NGO, corporation, club, etc.
Broader types: Agent
"""
type Organization {
"""Name of the agent"""
  name: String
  """An employee of an organization"""
  employee: [Person]
  """The annual revenue of the organization"""
  revenue: Float
  """An organization this agent is a customer of"""
  customerOf: [Organization]
  """The unique identifier of the object"""
  _id: ID!
  """Types of the object"""
  _type(
    """Include inferred types for this object"""
    inferred: Boolean = false
  ): [String]
}

"""
A person
Broader types: Agent
"""
type Person {
  """Name of the agent"""
  name: String
  """Age of the person"""
  age: Int
  """The person is married"""
  isMarried: Boolean
  """An organization this agent is a customer of"""
  customerOf: [Organization]
  """The unique identifier of the object"""
  _id: ID!
  """Types of the object"""
  _type(
    """Include inferred types for this object"""
    inferred: Boolean = false
  ): [String]
}

"""
The mapping from types and properties of the GraphQL schema to the corresponding URIs of the structured data schema.
"""
type _CONTEXT {
  """@id"""
  _id: String
  """@type"""
  _type: String
  """http://example.com/Agent"""
  Agent: String
  """http://example.com/Organization"""
  Organization: String
  """http://example.com/Person"""
  Person: String
  """http://example.com/name"""
  name: String
  """http://example.com/age"""
  age: String
  """http://example.com/revenue"""
  revenue: String
  """http://example.com/isMarried"""
  isMarried: String
  """http://example.com/employee"""
  employee: String
  """http://example.com/customerOf"""
  customerOf: String
}

"""Get objects of specific types"""
type Query {
  """
  Get elements of the _CONTEXT object
  """
  _CONTEXT: _CONTEXT
 
  """Get objects of type: Agent"""
  Agent(
    """
    The number of the consecutive results page to be returned by the query
    """
    page: Int = 1
    filter: Agent_FILTER
    """Include inferred objects of this type"""
    inferred: Boolean = false
  ): [Agent]


  """Get objects of type: Organization"""
  Organization(
    """
    The number of the consecutive results page to be returned by the query
    """
    page: Int = 1
    filter: Organization_FILTER
    """Include inferred objects of this type"""
    inferred: Boolean = false
  ): [Organization]


  """Get objects of type: Person"""
  Person(
    """
    The number of the consecutive results page to be returned by the query
    """
    page: Int = 1
    filter: Person_FILTER
    """Include inferred objects of this type"""
    inferred: Boolean = false
  ): [Person]
}

"""Filter on type: Agent"""
input Agent_FILTER {
  """Possible values on field: _id"""
  _id: [ID]
  """Possible values on field: name"""
  name: [String]
  """Possible values on field: customerOf"""
  customerOf: [ID]
}

"""Filter on type: Organization"""
input Organization_FILTER {
  """Possible values on field: _id"""
  _id: [ID]
  """Possible values on field: name"""
  name: [String]
  """Possible values on field: employee"""
  employee: [ID]
  """Possible values on field: revenue"""
  revenue: [Float]
  """Possible values on field: customerOf"""
  customerOf: [ID]
}

"""Filter on type: Person"""
input Person_FILTER {
  """Possible values on field: _id"""
  _id: [ID]
  """Possible values on field: name"""
  name: [String]
  """Possible values on field: age"""
  age: [Int]
  """Possible values on field: isMarried"""
  isMarried: [Boolean]
  """Possible values on field: customerOf"""
  customerOf: [ID]
}

"""CRUD operations over objects of specific types"""
type Mutation {
  """Delete an object"""
  DELETE(
  """An id of the object to be deleted"""
  _id: ID
  ): Boolean

  """Perform mutation over an object of type: Agent"""
  Agent(
  """The type of the mutation to be applied"""
  type: MutationType = PUT
  """The input object of the mutation"""
  input: Agent_INPUT!
  ): Boolean

  """Perform mutation over an object of type: Organization"""
  Organization(
  """The type of the mutation to be applied"""
  type: MutationType = PUT
  """The input object of the mutation"""
  input: Organization_INPUT!
  ): Boolean

  """Perform mutation over an object of type: Person"""
  Person(
  """The type of the mutation to be applied"""
  type: MutationType = PUT
  """The input object of the mutation"""
  input: Person_INPUT!
  ): Boolean
}

"""Input object of type: Agent"""
input Agent_INPUT {
  """The unique identifier of the object"""
  _id: ID!
  """Name of the agent"""
  name: String
  """An organization this agent is a customer of"""
  customerOf: [ID]
}

"""Input object of type: Organization"""
input Organization_INPUT {
  """The unique identifier of the object"""
  _id: ID!
  """Name of the agent"""
  name: String
  """An employee of an organization"""
  employee: [ID]
  """The annual revenue of the organization"""
  revenue: Float
  """An organization this agent is a customer of"""
  customerOf: [ID]
}

"""Input object of type Person"""
input Person_INPUT {
  """The unique identifier of the object"""
  _id: ID!
  """Name of the agent"""
  name: String
  """Age of the person"""
  age: Int
  """This person is married"""
  isMarried: Boolean
  """An organization this agent is a customer of"""
  customerOf: [ID]
}

enum MutationType {
  """
  Put the item into the database. If already exists - overwrite it. 
  """
  PUT
}
```

## JSON-LD context
```json
{
    "_type": "@type",
    "_id": "@id",
    "Agent": "http://example.com/Agent",
    "Organization": "http://example.com/Organization",
    "Person": "http://example.com/Person",
    "name": {
        "@id": "http://example.com/name",
        "@type": "http://www.w3.org/2001/XMLSchema#string"
    },
    "age": {
        "@id": "http://example.com/age",
        "@type": "http://www.w3.org/2001/XMLSchema#integer"
    },
    "revenue": {
        "@id": "http://example.com/revenue",
        "@type": "http://www.w3.org/2001/XMLSchema#decimal"
    },
    "isMarried": {
        "@id": "http://example.com/isMarried",
        "@type": "http://www.w3.org/2001/XMLSchema#boolean"
    },
    "employee": {
        "@id": "http://example.com/employee",
        "@type": "@id"
    },
    "customerOf": {
        "@id": "http://example.com/customerOf",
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