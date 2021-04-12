A data dictionary is a collection of names (including synonyms and past
names), definitions, and attributes used in an information system. A
Data Dictionary has been compiled for the carcase schema based on the
data dictionaries, file descriptions, and other documentation provided
for each of the current and planned carcase integrations.

The data dictionary developed for the common carcase schema is provided
below. For the common carcase schema, the data dictionary is simpler
than might be anticipated by examining the source documentation or data
dictionaries:

-   Fields that were previously documented separately such as
    Establishment ABN and Operator ABN for Disease and MSA (two fields
    and two source documents) can be represented by a single definition
    -- the LEI Code or ABN -- because the conceptual object model allows
    multiple organisation entities, each with different "interests".

-   Many observations that were previously represented separately in
    source document data dictionaries can now be represented by the
    "value" field for each observation entity, providing the observation
    entity also has a correct combination of standard, metric, method,
    and units. Lists of these standards and metrics, together with their
    methods, units, and any qualifiers will be required to implement the
    schema.

| Class | Attributes        | Data Type                                                                   | Required | Description |  Source |
| ----- | ----------------- | --------------------------------------------------------------------------- | :------: | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| animal | animalIdentifiers | Array of identifiers                                                        |  Y       | URN identifier of an externally meaningful ID such as EID, birthTag, currentTag, birthHerdCode etc                                        | LDL \"RFID\", MSA \"RFID\", Disease \"NlisRfid\", Disease \"NlisNumber\", LDL \"NLIS_ID\", MSA \"NLIS\", NLIS \"ID\" |
| animal | breedLevel        | integer                                                                     |          | Level the breed is being described                                                                                                        | | NLIS \"QualBreedLevel\"  |
| animal | breedMix          | integer                                                                     |          | Breed mix (parentage) of the animal                                                                                                       | | NLIS \"BreedMix\" |
| animal | gender            | Enumeration (Male, Female, Bull)                                            |          | Enumeration for sex of animal using species-independent English names. Includes neuter/cryptorchid variations. Refer iscAnimalGenderType. | LDL \"Gender\", MSA \"MsaSex\", MSA \"AusSex\"; NLIS \"CarcSex\" |
| animal | hgpFree           | Enumeration (Y, N)                                                          |          | Hormone Growth Promotant free (consignment or carcase)                                                                                    | MSA \"HGP\", NLIS \"CarcHGPFree\" |
| animal | idLocation        | Enumeration (LE, RE, LH, RH, NS, CH, RU, U). See code set 244 - ID Location |          | Location including implant area of the ID device                                                                                          | NLIS \"QualIDLocation \" |
| animal | idTechType        | Enumeration - See code set 245 - ID Technology Type                         |          | The technology used for the ID                                                                                                            | | NLIS \"QualIDTechType \" |
| animal | meta              | \<metdata\>                                                                 |          |                                                                                                                                           |     |
| animal | residueFree       | Enumeration (Y, N)                                                          |          | Free of residues contamination (consignment or carcase)                                                                                   | NLIS \"CarcResidueFree\" |


