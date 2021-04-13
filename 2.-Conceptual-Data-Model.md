A conceptual data model shows the relationship between conceptual entities and provides examples of the data elements within those conceptual entities. 

![main page](https://github.com/Integrity-Systems-Company/common_carcase_schema/blob/main/images/ObjectModel%202021-04-12.png)

*Figure 1: Conceptual Data Model*

The data elements illustrated on the diagram are not comprehensive but
do enable a reader to find where the data elements in which they are
particularly interested might belong.

The data model is coloured to aid readability in this document:

-   ![Yellow entities](https://github.com/Integrity-Systems-Company/common_carcase_schema/blob/main/images/Yellow.png) represent industry participants such as
    processors, plants, source and producer PICs, and operators. In
    keeping with the approach pioneered by ICAR and used in the original
    draft schema, these are derived from the "Organization" entity
    documented at schema.org *[1]*. This entity provides many useful data
    elements, including the legal name and global location number of an
    organisation or site, contact information, and leiCode (legal entity
    identifier code -- the international representation of an ABN).
    Extensions to the "Organization" entity allow definition of industry
    organisations that have a set of identifiers (such as MSA and
    AUS-MEAT registrations for plants).

-   ![Red entities](https://github.com/Integrity-Systems-Company/common_carcase_schema/blob/main/images/Red.png) provide information about a lot of animals and the
    context or supply chain location in which carcase information is
    recorded. These entities include a "consignment" of animals received
    by a plant with a declaration; a "lot" of animals from that
    consignment which are processed together in sequence; a "supply
    chain location" including plant, chain, and location identifier, and
    the identification details for each animal (such as NLIS
    identifiers).

-   ![Orange entities](https://github.com/Integrity-Systems-Company/common_carcase_schema/blob/main/images/Orange.png) are reference values that support identification
    of the specific standard (including AUS-MEAT and MSA standards),
    metric (for instance "Fat Depth", "Hot Standard Carcase Weight", or
    "Marbling") and method and qualifier used for an observation.

-   ![Green entities](https://github.com/Integrity-Systems-Company/common_carcase_schema/blob/main/images/Green.png) will support delivery of carcase observations,
    identifying the carcase, the date, time, and point of observation,
    and a set of observation values -- each with its standard, metric,
    method, and optionally qualifier.

The general approach taken in the conceptual data model design is based
on modelling undertaken by the W3C (World Wide Web Consortium)
schema.org community group *[2]*, and by the ICAR (International Committee
for Animal Recording) animal data exchange working group *[3]*, though it
is specific to carcase data and the information provided by the workshop
participants.

## Entities

The following describes the entities identified in the object model.

### Animal 

The animal entity records specific animal details including life and
identification data and fields that pertain to the live animal.

### Carcase 

A carcase identifies a single animal which is processed at a plant. It
has identifying information and a number of observations or sets of
observations.

Rather than grouping specific carcase attributes into entities that may
be collected in a single process, we have taken a more generalised
approach with each attribute recorded as an observation. Observations
recorded by an operator at the same time are grouped as an observation
set.

The benefits of this approach include much greater flexibility. As soon
as an observation has been made it may be transmitted to the data
warehouse without waiting for other observations. The approach provides
for operational differences between plants and copes better with any
future changes or new technology.

### Consignment

A consignment documents a specific set of animals delivered from a
source property to a processing plant. Details include when the
consignment was shipped and received, the source and destination of the
consignment, the reference of the NVD or eNVD, the number of animals
consigned and received and identifies the parties with an interest in
the consignment. The entity may also include any animal data recorded
for the group or consignment such as feed type, residue status, hours
off feed and water.

### Device 

Device provides details of a device performing an observation or set of
observations including identification and descriptive information, the
technology and delivery mechanism employed and the versions of the
software and hardware.

### IndustryOrganisation

IndustryOrganisation defines any organisation fields that are not
provided by schema.org Organization. In particular, it will store an
array of registered identifiers for organisations in specific schemes
like AUS-MEAT, MSA, NLIS.

### InterestedParty

An interested party identifies the specific interests of an organisation
in the system. For example, interests will include source, owner,
operator, saleyard. The entity includes PIC details.

### Method 

Method identifies the standard method used to determine the value of a
metric.

### Metric 

Metric identifies each metric that may be measured under a standard.

### Observation

The observation entity identifies the observation set it belongs to, the
metric or measure being observed, the method applied to produce the
metric, the standard pertaining to the method and metric and the value
of the observed metric. For numeric metrics it also records the units
and resolution of the value. There may also be a qualifier applied to
the metric (for example fat site).

### Observation Set

An observation set defines a set of observations on a carcase, side or
primal recorded by an operator or automatically at a specified
date-time. The set records the date and time of the observation, the
supply chain location where it was recorded, the observer or operator
making the observation, the state of the carcase, the device used to
perform the observation and the array of observations for the carcase,
side or primal.

### Observer 

Observer identifies the observer or operator performing the observation
set.

### Organization

Organization is from schema.org and defines the standard organisation
fields. It applies to all participating organisations and
sub-organisations representing processors, plants, supply properties and
owners of livestock. This entity includes all common organisation
information including the legal name of the organisation, a description,
geographic co-ordinates, and contact details such as phone, email and
addresses.

### Processing Lot

A processing lot describes a group or batch of animals from a single
consignment that are processed together. It identifies the chain where
the animals were killed, when the lot was slaughtered, the specie, the
body numbers, and parties interested in the lot and the target market.

### Processor and Plant

Processor is a specific type of Industry Organisation.

A processor may have one or more plants. Plant has been defined as a
specific entity to enable any future requirement for attributes of
plants.

### Qualifier 

Qualifier identifies a set of valid values that may further describe a
metric.

### Supply Chain Location

A supply chain location is an extension of the plant class that
identifies the chain in the plant and its production process.

### Standard 

Standard identifies the standard under which the method is defined, and
the metric is measured.

## Examples of Standards and Metrics

### Standard 

| Standard |
| -------- |
| AUS-MEAT |
| MSA      |
| DEXA     |
| Disease  |

### Metric 

| Standard   | Metric       |
| -----------| -------------|
| AUS-MEAT   | marbling     |
| MSA        | marbling     |
| MSA        | ossification |
| MSA        | hump         |
| AUS-MEAT   | hotCarcaseWt |
| AUS-MEAT   | fatDepth     |
| DEXA       | primalLean   |

Note that the same metric may be in more than one standard (e.g.
marbling).

*[1]: Organization entity found at <https://schema.org/Organization>*

*[2]: See <https://schema.org/docs/about.html>*

*[3]: See
    <https://www.icar.org/index.php/technical-bodies/working-groups/animal-data-exchange-wg/>
    and the body of work at <https://github.com/adewg/ICAR>*
