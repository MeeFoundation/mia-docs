# Info

> Created by Claude; not proofread yet.

## Purpose

What Info keeps and how readers reach it ([ADR-0023](../../../../architecture/adr/0023-pod-tools-every-host-shares-are-part-of-the-platform.md)). Info keeps claims: each is about a subject, someone or something the pod is about, and carries one value of an ontology type whose shape the value fits. Nothing is modelled as "Ginger has a medication field"; there is a claim, about Ginger, whose value is a `PetMedicationRecord`. Info places each claim as a record of the platform's claim kind, and reflects every claim the pod holds into its zone of the graph through the graph query engine's interface ([ADR-0019](../../../../architecture/adr/0019-pods-read-through-a-graph-query-engine.md)), where readers find them. Which of the ontology's types a claim can carry, and the type a subject takes when its claim names none, are the host's.

## ADDED Requirements

### Requirement: A claim is one record of the claim kind

Info SHALL place each claim as one record of the platform's claim kind, whose payload is a JSON object with exactly these members: `format`, the string `info/1`; `claim_id`; `subject`, an object of exactly `subject_id`, `display_name` and `type_id`; `type_id`, the claim's type; `value`; `at`, milliseconds since 1970 by the writer's clock; and `device`, where the writer names one. Who made a claim SHALL be the member the record is placed under, which the record store sets. A claim record of any other format SHALL be left alone: Info reads nothing into it and reflects nothing of it.

**Example:** Alice's claim that Ginger takes Clavamox, placed under Alice's name:

```json
{"format":"info/1","claim_id":"c-7f3a","subject":{"subject_id":"subject-1b2c3d4e","display_name":"Ginger","type_id":"mee:Subject:v1"},"type_id":"mee:PetMedicationRecord:v1","value":{"medication":[{"brand_name":"Clavamox"}]},"at":1765790000000,"device":"phone"}
```

#### Scenario: A claim of another format is left alone

- **WHEN** a pod holds a claim record `{"at":1761670000000,"key":"site","value":"x"}` and Info catches up
- **THEN** Info's zone holds no claim and no subject

### Requirement: A claim is checked before it is placed

Info SHALL refuse a claim, and place nothing, when its type is not one a claim can carry, when its value does not fit its type's shape by the check the graph query engine makes, or when its id is already a claim in the pod. A claim made without an id SHALL be given a random one.

**Example:** Alice makes a claim about Ginger whose `medication` is a sentence rather than a list of medications. It is refused with the reason, and the pod holds no more records than before.

#### Scenario: A claim that does not fit is refused and nothing is placed

- **WHEN** a member makes a claim whose value does not fit its type, then one whose type is a subject type, then one under the id of a claim already made
- **THEN** each is refused, and the pod holds no record of any of them

### Requirement: Every claim the pod holds is reflected into the graph

Info SHALL write each claim the pod holds into its zone of the pod's partition, under the claim's id as key and name, as a node of the claim's type with the claim's value, its writer as author, its time and its device, about its subject. Where several records hold one claim id, the newest by time and then by record SHALL stand. Info SHALL write each subject into a zone of its own, under the subject's id, labelled and typed as the newest claim about it names it, of the default subject type where that type is no subject type. A key's revision SHALL be the record it stands on, and a key whose revision is unchanged SHALL NOT be written again. A claim Info makes SHALL be reflected before the call returns, so its writer reads it at once; a claim another member made SHALL be reflected when Info next catches up.

**Example:** Alice claims that Ginger takes Clavamox. Once the record reaches Bob's phone and his Info catches up, Bob finds the claim about "ginger" in his own graph, written by Alice. Bob's claim about "  ginger " that Ginger takes Amoxil is about the same subject, which then carries 2 claims.

#### Scenario: A claim one member makes is read by the other

- **WHEN** Alice makes a claim about "Ginger", and Bob, a member of the pod with a graph of his own, catches up and then makes a claim about "  ginger "
- **THEN** Bob finds Alice's claim about "ginger", written by Alice; his claim is about the same subject; and once Alice catches up, the subject carries 2 claims and a filter on the brand name finds Bob's claim alone

### Requirement: A subject is found by the name a person says

Info SHALL find the subject a person names by its id, or by its name with case and spacing ignored, among the subjects the pod's claims are about. Where no name matches, a find SHALL take a subject whose name contains the given one or is contained in it, for a name of 3 characters or more. A subject no claim is about yet SHALL be made with a random id and the name as given.

**Example:** the pod's claims are about "Ginger the cat". A find about "Ginger" finds its claims; a claim about "ginger the cat" is about that subject; a claim about "Pepper" is about a new subject.

#### Scenario: A subject is found by its name, or by part of it

- **WHEN** the pod's claims are about "Ginger the cat" and "Pepper", and a person names `s2`, Pepper's id, then "  ginger THE cat", "Ginger", "Gi" and "Saffron"
- **THEN** the first finds Pepper, the next two find Ginger the cat, and the last two find no subject

### Requirement: A form is a type's shape laid out for a person

Info SHALL lay out a type as a form: one input per scalar field, of the kind the field's primitive calls for, a group per nested type, a repeatable row per list, each with whether it is required. A filled form SHALL read back as a value of the type with every blank input dropped, so a field left empty is absent, and the value SHALL then be checked as any claim's is.

**Example:** the form of `PetMedicationRecord` has a repeatable group `medication`. Filled with the active ingredients "Amoxicillin" and a blank, the dose form " tablet " and no end date, it reads back with the one ingredient, the dose form "tablet", and no `end_date`.

#### Scenario: A filled form makes a claim

- **WHEN** a member reads the form of `PetMedicationRecord`, fills it with a blank ingredient, a dose form with spaces around it and no end date, and makes a claim of what it reads back as
- **THEN** the value holds one ingredient, the dose form trimmed and no end date, and the claim is placed
