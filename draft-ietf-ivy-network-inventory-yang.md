---
title: "A Base YANG Data Model for Network Inventory"
abbrev: "Network Inventory YANG"
category: std

docname: draft-ietf-ivy-network-inventory-yang-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: Operations and Management
workgroup: IVY Working Group
keyword:
 - YANG
 - network inventory
 - hardware inventory
venue:
#  group: WG
#  type: Working Group
#  mail: WG@example.com
#  arch: https://example.com/WG
  github: "ietf-ivy-wg/network-inventory-yang"
  latest: "https://ietf-ivy-wg.github.io/network-inventory-yang/draft-ietf-ivy-network-inventory-yang.html"

author:
  -
    name: Chaode Yu
    org: Huawei Technologies
    email: yuchaode@huawei.com
  -
    name: Sergio Belotti
    org: Nokia
    email: s.belotti.ietf@gmail.com
  -
    ins: J-F. Bouquier
    name: Jean-Francois Bouquier
    org: Vodafone
    email: jeff.bouquier@vodafone.com
  -
    name: Fabio Peruzzini
    org: FiberCop
    email: fabio.peruzzini@fibercop.com
  -
    name: Phil Bedard
    org: Cisco
    email: phbedard@cisco.com
  -
    name: Italo Busi
    org: Huawei Technologies
    email: italo.busi@huawei.com

contributor:
  -
    name: Aihua Guo
    org: Futurewei Technologies
    email: aihuaguo.ietf@gmail.com
  -
    name: Victor Lopez
    org: Nokia
    email: victor.lopez@nokia.com
  -
    name: Bo Wu
    org: Huawei Technologies
    email: lana.wubo@huawei.com
  -
    name: Chenfang Zhang
    org: China Unicom
    email: zhangcf80@chinaunicom.cn
  -
    name: Oscar Gonzalez de Dios
    ins: O. Gonzalez de Dios
    org: Telefonica
    email: oscar.gonzalezdedios@telefonica.com
  -
    name: Nigel Davis
    org: Ciena
    email: ndavis@ciena.com
  -
    name: Roberto Manzotti
    org: Cisco
    email: rmanzott@cisco.com

normative:
  ISO_IEC_15418:
    title: Information technology - Automatic identification and data capture techniques - GS1 Application Identifiers and ASC MH10 Data Identifiers and maintenance
    author:
      org: ISO/IEC
    date: 2016-03
    seriesinfo:
      ISO/IEC: 15418:2016
    target: https://www.iso.org/standard/67405.html
  ISO_IEC_15459-4:
    title: "Information technology - Automatic identification and data capture techniques - Unique identifiers - Part 4: Individual products and product packages"
    author:
      org: ISO/IEC
    date: 2014-11
    seriesinfo:
      ISO/IEC: 15459-4:2014
    target: https://www.iso.org/standard/54782.html

informative:
  TMF_SD2-20:
    title: SD2-20_Equipment Model
    author:
      org: TM Forum
    date:  May 2008
    seriesinfo: TMF MTOSI 4.0, Network Resource Fulfilment (NRF), SD2-20
    target: https://www.tmforum.org/resources/suite/mtosi-4-0/
  OpenConfig:
    title: OpenConfig Public Release v5.6.0
    author:
      org: OpenConfig Working Group
    date:  January 2026
    seriesinfo: Release 5.6.0
    target: https://github.com/openconfig/public/tree/v5.6.0/

--- abstract

This document defines a base YANG data model for reporting network inventory.

The model can be used directly, as is, to report physical hardware inventory
(including basic running software attributes).
It also provides a generalized, application- and technology-agnostic foundation
that can be augmented with technology- or application-specific inventory details.

--- middle

# Introduction {#intro}

This document defines a base YANG data model for reporting network inventory
that is application- and technology-agnostic.  The
base data model can be augmented to describe application- and technology-specific information.
Note that the usage of the term "network inventory", in the context of this document, is to indicate that it is
describing "network-wide" scope inventory information.

Network inventory is a foundation for network management in all types
of networks. Network operators need to keep a record of what equipment
is planned and installed in their networks (including a variety of
information such as product name, vendor, product series, embedded
software, and hardware/software versions). Network inventories may
be constructed from management system data to represent the expected
devices present in a network, and also be used to audit and catalog
what devices are discovered in the network, and to expose that
information consistently.

Network inventory management is a critical component for ensuring the infrastructure remains up-to-date (e.g., identifying assets that need to be upgraded or decommissioned), stays healthy (e.g., auditing to identify faulty elements), and is maintained to meet performance objectives.
Also, network inventory management allows operators to keep track of which devices are deployed in their networks, including relevant embedded software and hardware versions.

Exposing standard interfaces to retrieve information relating to network element components as maintained in an inventory provides key enablers for many applications. For example, {{?I-D.ietf-teas-actn-poi-applicability}} identifies a gap relating to the lack of YANG data models that could be used at Abstraction and Control of TE Networks (ACTN) Multi-Domain Service Coordinator-Provisioning Network Controller Interface (MPI) level to report whole or partial network hardware inventory information available at domain controller level towards
upper layer systems (e.g., Multi-Domain Service Coordinator (MDSC) or Operations Support Systems (OSS) layers).

{{!RFC8348}} defines a YANG data model for the management of the hardware on a single server and, therefore, it is more applicable to the domain controller towards the network elements rather than at the northbound interface of a network controller (e.g., toward an application or another hierarchical network controller). However, the YANG data model defined in {{!RFC8348}} has been used as a reference for defining the YANG network inventory data model presented in this document.

Per the definition of {{?RFC8309}} and {{?RFC8969}}, the YANG data model defined in {{!RFC8348}} is a device model while the YANG data model defined in this document is a network model.

As outlined in {{operational}}, the base network inventory model provides a read-only perspective of the installed network inventory data the controller is aware of. Therefore, other inventory data (e.g., inactive assets, warehouse spares, or planned assets) are outside the scope of this data model.

The distinction between a temporarily unreachable network element and one that has been removed from the network is outside the scope of this document and depends on the discovery mechanism used by the controller.

As outlined in {{overview}}, the base inventory YANG data model supports only physical network elements but generalizes the network element definition to allow supporting other types of network elements through adequate augmentations.

{{overview}} provides an overview of the YANG data model defined in this document, which consists of one YANG module "ietf-network-inventory" defined in {{nwi-yang}}. {{nwi-tree}} provides the tree diagram of this YANG data model.

{{oc-comparison}} provides a mapping between the network inventory YANG data model defined in this document and the OpenConfig Platform model, which can be used by a network controller to discover the device data to expose in the network inventory.

{{scalability}} provides further information on the efficiency and scalability concerns discovered during the integration with Inventory OSS in some operator networks.

{{port-examples}}, {{multi-chassis-examples}}, and {{non-modular-examples}} provide JSON examples illustrating how to use this YANG data model.

This YANG data model is application- and technology-agnostic (that is, valid for IP/MPLS, optical, and
microwave networks as well as optical local loops, access networks, core networks, data centers, etc.) and can be augmented to
include required application- and technology-specific inventory details together with specific hardware or software component's attributes.

The base inventory YANG data model is scoped to cover the common use cases for inventory but at a network-wide level, and can be used directly, as is, to report physical hardware and basic software information.

## Editorial Note (To be removed by RFC Editor)

> Note to the RFC Editor: This section is to be removed prior to publication.

This document contains placeholder values that need to be replaced
with finalized values at the time of publication.  This note
summarizes all of the substitutions that are needed.

Please apply the following replacements:

- XXXX --> the assigned RFC number for this I-D
- 2026-11-18 --> the actual date of the publication of this document

# Terminology and Notations

## Requirements Notations

{::boilerplate bcp14}

## Terminology

The following terms are defined in {{!RFC7950}} and are not redefined here:

- server
- augment
- data model
- data node

The following term is defined in {{!RFC6241}} and is not redefined here:

- state data

The following terms are defined in {{?RFC8453}} and are not redefined here:

- Abstraction and Control of TE Networks (ACTN)
- Multi-Domain Service Coordinator (MDSC)
- Provisioning Network Controller (PNC)
- MDSC-PNC Interface (MPI)

The following terms are defined in the description statements of the corresponding YANG identities, defined in {{!IANA.iana-hardware}}, and are not redefined here:

- backplane
- battery
- cpu
- fan
- module
- power supply: for the "power-supply" YANG identity {{!IANA.iana-hardware}}
- sensor
- stack
- storage device: for the "storage-drive" YANG identity {{!IANA.iana-hardware}}

Also, the document makes use of the following terms:

Chassis:
: A field replaceable equipment with a particular structural format and dimensions.
A chassis can, but does not need to, include spaces (called slots) to take cards.
: Elsewhere, a chassis can be called shelf, sub-rack, stand-alone unit, etc.

Port:
: A component where networking traffic can be received and/or transmitted, e.g., by attaching networking cables.
: In case of pluggable ports, the port may be empty when no pluggable module is plugged in.

Network inventory:
: A collection of data for network elements and their components with network-wide scope, managed by a specific management system.

Physical network element:
: An implementation or application specific group of components (e.g., hardware components).

Network element:
: The generalization of the physical network element definition.

Hardware component:
: A general definition of category of components as defined in {{!RFC8348}} and {{!IANA.iana-hardware}} (e.g., backplane, battery, container, central processing unit (CPU), chassis, fan, module, port, power supply, sensor, stack, and storage device components).
: The list of hardware components can be extended in future versions of {{!IANA.ianaentity-mib}} (and, consequently, of {{!IANA.iana-hardware}}).

Component:
: A further extension of the hardware component definition to include other inventory objects which can be managed, from an inventory perspective, in the same way as hardware components.

Card:
: A pluggable equipment with a particular structural format and dimensions which can be inserted into one or more slots (or sub-slots). A card can have spaces (called sub-slots) to take other cards.
: Elsewhere, a card can be called board, module, circuit pack, etc.

Slot:
: A space in a chassis that can be equipped with one card, which may be chosen from a limited range of types of cards. A slot can be subdivided into smaller spaces (called sub-slots) that can also be part of a card.

Container:
: A hardware component class that is capable of containing one or more removable physical entities (e.g., a slot in a chassis is containing a board).
: Within this document, the term "container" represents a hardware component class capable of containing one or more removable physical entities, e.g., a slot in a chassis capable of containing a board.
: Elsewhere, a container can be called holder.

## Tree Diagrams

The meanings of the symbols in the YANG tree diagrams are defined in {{?RFC8340}}.

## YANG Prefixes

  {{tab-prefixes}} lists the prefixes of the YANG modules that are used in this document.

| Prefix | YANG Module                     | Reference     |
| ------ | ------------------------------- | ------------- |
| inet   | ietf-inet-types                 | {{Section 4 of !RFC9911}}  |
| yang   | ietf-yang-types                 | {{Section 3 of !RFC9911}}  |
| ianahw | iana-hardware                   | {{!IANA.iana-hardware}} |
| nwi    | ietf-network-inventory          | RFC XXXX      |
{:#tab-prefixes title="Prefixes and corresponding YANG modules"}

## Artwork folding

This document uses artwork folding {{?RFC8792}} for better formatting.

# YANG Data Model for Network Inventory Overview {#overview}

The base network inventory model, defined in this document, provides a list of network elements and network element components.

The information in the data model is discovered by the controller through mechanisms which are outside the scope of this document.

In case some information is not provided by the device, the network controller SHALL omit this information unless this information is known by other sources of information (e.g., through local configuration within the network controller).

## Data Model Design {#design}

The "network-inventory" top level container is defined to support reporting other types of network inventory objects, besides the network elements and network element components.

These additional types of network inventory objects can be defined, together with the associated YANG data model and the rationale for managing them as part of the network inventory, in other documents providing application- and technology-specific companion augmentation data models, such as
{{?I-D.ietf-ivy-network-inventory-location}}.

The network element definition is generalized to support physical
network elements and other types of components' groups that can be managed as physical network elements from an
inventory perspective.

Physical network elements are usually devices such as hosts, routers,
terminal servers, and the like, which have management agents responsible
for performing the network management functions requested by the
network management stations ({{?RFC6632}}).

The "ne-type" YANG identity is defined as a base identity to describe the type of a network element. This document defines only the "ne-physical" identity. Other types of network elements can be defined in other documents, together with the associated YANG identities and the rationale for managing them as network elements from an inventory perspective.

The component definition is also generalized to support any types of
component inventory objects that can be managed as hardware components from an inventory perspective.

The top-level "components" container exposes a list of components, within each network element, and other parameters.

Different component types can be distinguished by the class of component. The component "class" is defined as a union between the hardware class identity, defined in "iana-hardware", and the "non-hardware-class" identity, defined in this document.

Other component types can be defined in other documents, together with the associated YANG identities and the rationale for managing them as components from an inventory perspective.

The identity definition of additional types of "ne-type" and "non-hardware-class"
identity of component are outside the scope of this
document and could be defined in application- and technology-specific companion augmentation data models, such as
{{?I-D.ietf-ivy-network-inventory-software}}.

Like in {{!RFC8348}}, rack, chassis, slot, sub-slot, board, and port are defined respectively as
"chassis", "container", "module" and "port" component classes, with generic attributes.

While {{!RFC8348}} is used to manage the hardware of a single server (e.g., a network element), the Network Inventory YANG data model is used to retrieve the base inventory information that a controller discovers from all the network elements with network-wide scope under its control.

However, the YANG data model defined in {{!RFC8348}} has been used as a reference for defining the YANG network inventory data model. This approach can simplify the implementation of this inventory model when the controller uses the YANG data model defined in {{!RFC8348}} to retrieve the hardware  from the network elements under its control.

## Common Attributes for Inventory Objects {#common-attributes}

For all the inventory objects, there are some common attributes, including:

uuid:
: The Universally Unique Identifier (UUID) of the inventory object, assigned by the server. Such identifiers are widely implemented with systems and designed to be globally unique.

name:
: A human-interpretable label of the inventory object, provided by a network operator or by the server. It could also be present on a Graphical User Interface (GUI).

alias:
: A human-interpretable label of the inventory object, provided by a network operator. It could also be present in a GUI instead of or in addition to the name.

description:
: A human-interpretable description of the inventory object, provided by a network operator or by the server. The description provides more detailed information to prompt users when performing maintenance operations etc.

### Common Attributes for Network Elements and Components

To be consistent with the component definition, the following attributes defined in {{!RFC8348}} for components are reused for network elements:

mfg-name:
: The name of the manufacturer of the entity (component or network element).

product-name:
: The vendor-specific and human-interpretable string describing the entity (component or network element) type.
: It is expected that vendors assign unique product names to different entities within the scope of the vendor.

Other software-related attributes are defined in {{sw-inventory}} and applicable to network elements and components.

## Network Element

In addition to the common attributes defined for network elements and components in {{common-attributes}}, the following attributes are defined for the network elements:

ne-id:
: The identifier that uniquely identifies the network element (NE) within the network, assigned by the server since the network elements cannot guarantee that their local  identifier is unique within the network.
: The "ne-id" MUST be assigned such that the same network element will always be identified through the same identifier, even if the network elements get disconnected from the network controller. Mechanisms to ensure this (e.g., checking the "mfg-name", "product-name", management IP address, and physical location) are implementation specific and outside the scope of this document.

ne-type:
: The type of network element (e.g., physical network element). See {{design}} for the definition of NE types.

product-rev:
: A vendor-specific product revision string for the NE.

## Components {#ne-component}

The YANG data model for network inventory mainly follows the same approach as {{!RFC8348}} and reports the network hardware inventory as a list of components with different types (e.g., chassis, module, and port).

In addition to the common attributes defined for network elements and components in {{common-attributes}}, the following attributes are defined for the components:

component-id:
: The identifier that uniquely identifies the component within the NE. It can be assigned by the NE or by the server.

class:
: The type of component (e.g., chassis, module, or port). See {{design}} for the definition of component types.

hardware-rev:
: The vendor-specific hardware revision string for the component.
: The preferred value is the hardware revision identifier actually printed on the component itself (if present).

mfg-date:
: The date of manufacturing of the component.

part-number:
: The vendor-specific part number of the component type, as defined in {{ISO_IEC_15418}} and {{ISO_IEC_15459-4}}.
: It is expected that vendors assign unique part numbers to different component types within the scope of the vendor.
: > Although the part number is often an alphanumeric string and not a number, this document uses this term since it is widely used and well known in the industry.

serial-number:
: The vendor-specific serial number of the component instance, as defined in {{ISO_IEC_15418}} and {{ISO_IEC_15459-4}}.
: It is expected that vendors assign unique serial numbers to different component instances at least within the scope of the part-number.
: > Although the serial number is often an alphanumeric string and not a number, this document uses this term since it is widely used and well known in the industry.

asset-id:
: An asset tracking identifier for the component, provided by a network operator.

is-fru:
: Indicates whether or not a component is considered a field-replaceable unit by the vendor.

uri:
: A list of Uniform Resource Identifiers (URIs) {{!RFC3986}} which provide additional identification information about the component.

parent:
: The list of the parent components that physically contain this component.
: Usually a component has only one parent component.
: Components which are contained within the network element have no parent component.
: Boards which occupy multiple slots have multiple parent components (one for each occupied slot).

parent-rel-pos:
: When this component is contained in the network element or in only one parent component and has sibling components, this attribute represents the relative position of this component with respect to the parent component among all the sibling components.

is-main:
: When the network element contains chassis components which can take or not the "main" role (e.g., in case of multi-chassis network elements), this attribute indicates whether the chassis is taking or not the "main" role. See, for example, {{multi-chassis-examples}}.

For state data like "admin-state", "oper-state", and so on, this document considers that they are related to device hardware management, not network inventory. Therefore, they are outside of the scope of this document. Same for the "sensor-data", they might be defined in some other performance monitoring data models instead of the inventory data model.

### Hardware Components

Other models (e.g., {{TMF_SD2-20}}) classify the hardware components into two groups: holder group and equipment group. The holder group contains rack, chassis, slot, and sub-slot while the equipment group contains network-element, board, and port. This data model, like {{!RFC8348}}, does not follow this classification and manages all the hardware components without distinguishing between holder and equipment groups.

See {{port-examples}}, {{multi-chassis-examples}}, and {{non-modular-examples}} for concrete hardware component examples.

{{fig-hw-inventory-object-relationship}} describes the relationship between typical inventory objects in a physical network element.

~~~~ aasvg
{::include figures/hw-inventory-object-relationship.txt}
~~~~
{:#fig-hw-inventory-object-relationship title="Relationship between typical inventory objects in physical network elements"}

The "iana-hardware" module {{!IANA.iana-hardware}} defines YANG identities for
the hardware component types in the IANA-maintained "IANA-ENTITY-MIB"
registry.

Some of the definitions taken from {{!RFC8348}} are based on the ENTITY-MIB {{!RFC6933}}.

Additional attributes of specific hardware, such as CPU,
storage, port, or power supply are defined in the hardware extension.

### Software Components {#sw-inventory}

Each instance of a network element or a component includes its own "software-rev" list which provides basic software attributes for each entity (network element and component).

The scope of the list is to provide information about the software images that are running within the related entity.

The term "software image" in this document refers to a software binary image which can be run on a system with lifecycle state (e.g., running, inactive/standby).

In this context, the term "running" refers to the lifecycle state (as opposed to
per-instruction execution state) of a software image that has been loaded and
started on the network element or component (as opposed to software images stored
in an inactive/standby lifecycle state), as discovered by the controller (see {{operational}}).
How a controller discovers and keeps synchronized running software information
as well as how it manages transient state
(e.g., reboot or loss of connectivity with the network element) are outside the scope of this document.

The data model supports scenarios where multiple software images can be running within the entity.
For example, one Operating System and one or more application software images can be running in a network element, and, in the same way, one bootloader, one firmware and one or more Field-Programmable Gate Array (FPGA) software images can be running on a component like a circuit pack.

For each software image running on the entity, the name and version information are provided.

The representation of inactive or standby software images within the
network inventory is outside the scope of this document and it can be
addressed by augmenting the base inventory model, such as the
extension defined in {{?I-D.ietf-ivy-network-inventory-software}}.

The software and hardware components share the same attributes of the
component and have similar replaceability requirements. Generally, the
device also has other software data, for example, one or more
records of software patches that have been applied.

Software upgrade, downgrade, and all software lifecycle control
operations (install, activate, deactivate, removal, etc.) are out of
scope of the network inventory model.

Richer software identification, such as references to Software
Bills of Materials (e.g., SPDX or CycloneDX), Concise Software
Identification (CoSWID) tags {{?RFC9393}}, or cryptographic digests of
software images, is outside the scope of the base inventory model.
Such information can be added by augmenting the "software-rev"
list, for example in {{?I-D.ietf-ivy-network-inventory-software}}.

## Differences from RFC 8348

This document re-defines some attributes listed in {{!RFC8348}}, based on some integration experience for network inventory data.

### Part Number

According to the description in {{!RFC8348}}, the attribute named "model-name" under the component is preferred to have a customer-visible part number value. The "model-name" data node identifier is not straightforward to understand, and therefore, in the base inventory data model the attribute is called "part-number".

### Component identifiers {#component-id}

There are some use cases where the name of the components are assigned and changed by the operator. In these cases, the assigned names are also not guaranteed to be always unique.

In order to support these use cases, the base inventory data model is not aligned with {{!RFC8348}} in defining the component name as the key for the component list.

Instead, the component "name" is defined as an optional attribute and the "component-id"
attribute is defined as the key for the component list (in alignment with the approach
followed for the "network-element" list).

### Association with the parent component

There are some use cases where the parent relative position is not reported as an integer but as a string.

In order to support these use cases and allow a straightforward match
between the relative position definition in the device and in the network inventory,
this model defines the "parent-rel-pos" data node as a string instead of as an integer.

If the device reports the relative position as an integer, e.g., using the device model defined in {{!RFC8348}}, the integer value reported by the device can be mapped into a string within the network inventory.

Furthermore, to support cases where a component is physically contained within multiple
parent components (e.g., a board occupying multiple slots), the "parent" data node
is defined as a "leaf-list" rather than a single "leaf" (as in {{!RFC8348}}).

In such multi-parent cases, each referenced parent is an atomic container
(such as a slot or sub-slot) that is fully occupied by that component.
Because the component occupies each parent container entirely, a relative
position within a single parent has no meaning, and the "parent-rel-pos" data node MUST be omitted.

If a physical slot can be shared by multiple boards, each partition is
modeled as a separate sub-slot container component.

### Manufacturing Date

The "mfg-date" data node in {{!RFC8348}} is defined as the "date of manufacturing of the managed component" using the "date-and-time" data type defined in {{!RFC9911}}.

While the time of day is typically not meaningful for hardware components, it can be useful for other types of components (e.g., software components). Therefore, this model defines the "mfg-date" data node as a "union" of the "date-and-time" and "date" data types defined in {{!RFC9911}}.

Although using a "union" adds some complexity and overhead to data parsing, cleaning, and normalization, this modeling approach is more versatile, flexible, and allows for a straightforward match between the manufacturing date definition in the device and in the network inventory. In particular, it avoids the need to use a dummy time value (such as "T00:00:00Z"), which would be indistinguishable from a valid timestamp.

# YANG Data Model for Network Inventory {#nwi-yang}

~~~~ yang
{::include yang/ietf-network-inventory.yang}
~~~~
{:#fig-nwi-yang title="Network inventory YANG module"
sourcecode-markers="true" sourcecode-name="ietf-network-inventory@2026-11-18.yang"}

# Operational Considerations {#operational}

The network inventory YANG data model defined in the document is intended to report the actual inventory data that a network controller knows of the network elements and components actually installed within the network. Therefore, this data model provides a read-only perspective of the network inventory information.

It is worth noting that some information reported within this YANG data model can be configured on the device through mechanisms which are outside the scope of this document.

As outlined in {{intro}}, per the definition of {{?RFC8309}} and {{?RFC8969}}, the network inventory model is a network model.

This information can be provided by a network controller to a higher level hierarchical network controller, to an Inventory OSS or to any other type of application which needs to discover the network inventory information.

For example, in the context of ACTN, the network inventory YANG data model can be used at the MPI interfaces, as defined in {{?RFC8453}}, or on an interface, not defined in {{?RFC8453}} between the MDSC and the Inventory OSS.

As outlined in {{overview}}, the information in the data model is discovered by the controller through mechanisms which are outside the scope of this document.

For example, the network controller can collect this information by reading it from the devices using the device model supported by the devices. This model does not constrain the device models used on the device: the YANG data model defined in {{!RFC8348}} is an option but other options (e.g., vendor specific interfaces or YANG data models) are also allowed.

Note that distinguishing between the cases where a NE is unreachable versus decommissioned depends on the mechanism used for discovering this information and is outside the scope of this document.

In case of hierarchical controllers, a hierarchical network controller can
also collect the network inventory information from its lower-level network
controllers using this YANG data model (or other mechanisms which are
outside the scope of this document) and report the combined network inventory
information to a higher-level network controller, to an Inventory OSS, or
to any other type of application which needs to discover the network inventory
information. When combining network inventories from lower-level network
controllers, the higher-level controller acts as
the server for its northbound interface and is responsible for ensuring that
the "ne-id" values remain unique within the combined "network-element" list it
exposes.

The inventory needs to be updated every time components are added or removed from the network. Protocol-specific mechanisms can be used to notify the client about these changes.

Since this YANG data model reports what is actually installed in the network, if a component (e.g., a board) is physically removed from the network, also its descendant components (e.g., daughter boards and ports) are also physically removed from the network and, as a consequence, from the inventory data being reported through this YANG data model.

If the inventory system defined by this document is to be deployed into a network which has a preexisting inventory system, it is worth noting that existing deployments are based on proprietary Inventory OSS and that the migration path is highly dependent on the specific proprietary solution. Therefore, the migration processes are operator dependent: it is expected that the deployment of the standard YANG-based solution on the controllers will take some time and its integration with existing Inventory OSSes will also take longer time. In a longer term, the network controllers could provide inventory information, using this YANG data model, also to next generation OSSes.

When this model is used, the source of truth for the inventory data in the scope of this model is the network controller providing this data. Some legacy inventory information (e.g., inactive assets, warehouse spares, procurement or commercial metadata) falls outside the scope of the base model.

## Transport Performance Considerations

Deployments of the data model defined in this document in large-scale
networks can generate substantial data payloads during full
inventory retrievals.
To prevent these large transfers from
causing network congestion or adversely impacting critical
operational traffic, congestion management of the underlying transport sessions is needed.

Operators can ensure that the transport method chosen for
retrieval either utilizes native congestion control mechanisms,
operates over network paths with pre-provisioned capacity, or
implements rate-limiting mechanisms (such as circuit breakers)
to safely throttle large-volume data transfers.

# Security Considerations {#security}

This section is modeled after the template described in {{Section 3.7.1
of ?RFC9907}}.

The "ietf-network-inventory" YANG module defines a data model that is
designed to be accessed via YANG-based management protocols, such as
Network Configuration Protocol (NETCONF) {{?RFC6241}} and RESTCONF {{?RFC8040}}.
These YANG-based management protocols (1) have to use a secure transport
layer (e.g., SSH {{?RFC4252}}, TLS {{?RFC9846}}, and
QUIC {{?RFC9000}}) and (2) have to use mutual authentication.

The Network Configuration Access Control Model (NACM) {{!RFC8341}}
provides the means to restrict access for particular NETCONF or
RESTCONF users to a preconfigured subset of all available NETCONF or
RESTCONF protocol operations and content.

Some of the readable data nodes in this YANG module may be considered
sensitive or vulnerable in some network environments.  It is thus
important to control read access (e.g., via get, get-config, or
notification) to these data nodes.

Specifically, the following subtrees and data nodes have particular sensitivities/vulnerabilities:

- "/nwi:network-inventory/nwi:network-elements"

> This subtree reports the inventory information for all the network elements and their hardware components deployed within the network (such as manufacturer names, product names, part numbers, and hardware revisions) as well as the running software images (including their names, revisions, and applied patches). Unauthorized access to this subtree can disclose these product and version details, allowing a malicious attacker to perform targeted attacks against network elements, hardware components, or software images with known vulnerabilities.

> In large networks, the massive volume of reported data can cause scalability issues, as reported in {{scalability}}. A malicious attacker could leverage this to cause resource exhaustion.

Modules that use the groupings that are defined in this document
should identify the corresponding security considerations. For example, reusing the "component-attributes" grouping may expose sensitive information.

# IANA Considerations

IANA is requested to register the following URI in the "ns"
registry within the "IETF XML Registry" group {{!RFC3688}}:

~~~~
   URI: urn:ietf:params:xml:ns:yang:ietf-network-inventory
   Registrant Contact: The IESG
   XML: N/A; the requested URI is an XML namespace.
~~~~

IANA is requested to register the following YANG module in the "YANG
Module Names" registry {{!RFC6020}} within the "YANG Parameters"
registry group.

~~~~
   Name:         ietf-network-inventory
   Maintained by IANA?  N
   Namespace:    urn:ietf:params:xml:ns:yang:ietf-network-inventory
   Prefix:       nwi
   Reference:    RFC XXXX
~~~~

--- back

# Network Inventory Tree Diagram {#nwi-tree}

{{fig-nwi-tree}} shows the tree diagram of the YANG data model defined in module "ietf-network-inventory" ({{nwi-yang}}).

~~~~ yangtree
{::include-fold yang/ietf-network-inventory.tree}
~~~~
{:#fig-nwi-tree title="Network Inventory Tree Diagram"
artwork-name="ietf-network-inventory.tree"}

# Comparison With OpenConfig Platform YANG Data Model {#oc-comparison}

Given that many devices implement OpenConfig, this appendix compares the OpenConfig Platform model, defined in {{OpenConfig}}, with the base network inventory model, defined in this document, to ensure network controllers can accurately report discovered data.

The OpenConfig platform data model, defined by the "openconfig-platform" and "openconfig-platform-types" modules in {{OpenConfig}}, is a device model that uses a generic component concept to describe internal components and containers, similar to the models in {{?RFC8348}} and in this document. Therefore, {{tab-oc}} compares the component attributes between the "openconfig-platform" YANG module in {{OpenConfig}} and the "ietf-network-inventory" module in {{nwi-yang}}.

| Attributes in "openconfig-platform" | Attributes in "ietf-network-inventory" | Remark |
| ----------------------------------- | -------------------------------------- | ------ |
| name                                | name                                   | In OpenConfig the name attribute is also a key (see {{component-id}}) |
| type                                | class                                  | See {{tab-oc-hw}} for the comparison between "oc-platform-type:OPENCONFIG_HARDWARE_COMPONENT" and "ianahw:hardware-class" |
| id                                  |                                        | Deprecated |
| location                            |                                        | Deprecated |
| description                         | description                            |        |
| mfg-name                            | mfg-name                               |        |
| mfg-date                            | mfg-date                               |        |
| hardware-version                    | hardware-rev                           |        |
| firmware-version                    | software-rev*                          | Items of "software-rev" list that provide firmware information |
| software-version                    | software-rev*                          | Items of "software-rev" list that provide software information |
| serial-no                           | serial-number                          |        |
| part-no                             | part-number                            |        |
| clei-code                           | uri                                    | CLEI code can be mapped into a URI as defined in {{?RFC4152}}  |
| removable                           | is-fru                                 |        |
| oper-status                         |                                        | State data |
| empty                               |                                        | If there is no other component that refers to a holder as a parent, it can be considered empty |
| parent                              | parent                                 | In OpenConfig, the "parent" data node is a "leaf" and not a "leaf-list" |
| redundant-role                      |                                        | Functional information, may be part of a future augmentation |
| last-switchover-reason              |                                        | State data |
| last-switchover-time                |                                        | State data |
| last-reboot-reason                  |                                        | State data |
| last-reboot-time                    |                                        | State data |
| switchover-ready                    |                                        | State data |
| temperature                         |                                        | Performance data |
| memory                              |                                        | Performance data |
| allocated-power                     |                                        | State/performance data |
| used-power                          |                                        | State/performance data |
| pcie                                |                                        | Alarm data |
| properties                          |                                        | Generic properties can be handled as part of "description" |
| subcomponents                       |                                        | Duplicated information with respect to the "parent" data node, to support reverse navigation from parent to children components |
{:#tab-oc title="Comparison between openconfig platform and inventory data models"}

As mentioned in {{ne-component}}, state data, performance data, and alarm data are out of scope of the data model defined in this document, and they should be defined in other data models separately. For the same reason some component specific structures in "openconfig-platform", like the one defined for fan, backplane, controller-card, etc., are considered out of scope since they provide specialized operational and alarm data for those components.

{{tab-oc-hw}} compares the identities derived from "oc-platform-type:OPENCONFIG_HARDWARE_COMPONENT" with those derived from "ianahw:hardware-class". This comparison highlights that the base network inventory model aligns with the OpenConfig Platform model also regarding hardware component "type"/"class" definition.

| "oc-platform-type:OPENCONFIG_HARDWARE_COMPONENT" | "ianahw:hardware-class" |
| ------------------------------------------------ | ----------------------- |
| CHASSIS                                          | chassis                 |
| BACKPLANE                                        | backplane               |
| FABRIC                                           | module                  |
| POWER_SUPPLY                                     | power-supply            |
| FAN                                              | fan                     |
| FAN_TRAY                                         | module                  |
| FAN_TRAY_CONTROLLER                              | module                  |
| SENSOR                                           | sensor                  |
| LINECARD                                         | module                  |
| CONTROLLER_CARD                                  | module                  |
| PORT                                             | port                    |
| USB_PORT                                         | port                    |
| TRANSCEIVER                                      | module                  |
| CPU                                              | cpu                     |
| STORAGE                                          | storage-drive           |
| INTEGRATED_CIRCUIT                               | module                  |
| WIFI_ACCESS_POINT                                | N/A (technology specific) |
| FPGA                                             | module                  |
{:#tab-oc-hw title="Comparison between openconfig-platform OPENCONFIG_HARDWARE_COMPONENT and IANA hardware-class derived identities"}

Overall, the analysis in this appendix confirms that the base network inventory YANG data model can be populated with data discovered from devices running OpenConfig.

# Efficiency Issue {#scalability}

During  the integration with Inventory OSS in some operator networks, some efficiency and scalability concerns have been discovered when synchronizing network inventory data for big networks. As outlined in {{security}}, these efficiency and scalability issues can pose security issues.

While implementing NACM {{!RFC8341}} and protocol-specific filtering mechanisms (e.g., RESTCONF filtering {{?RFC8040}}) mitigates these efficiency and scalability concerns, full resolution may require further protocol enhancements beyond the scope of this document.

Considering that relational databases are widely used by existing OSS systems and also by some network controllers, the inventory objects are most likely to be saved in different tables. With the model defined in this document, when doing a full synchronization, network controller needs to convert all inventory objects of each NE into component objects and combine them together into a single list, and then construct a response and send to OSS or MDSC. The OSS or MDSC needs to classify the component list and divide them into different groups, in order to save them in different tables. The combining-regrouping steps are impacting the network controller & OSS/MDSC processing, which may result in efficiency/scalability limitations in large scale networks.

An alternative YANG model structure, which defines the inventory objects directly, instead of defining generic components, has also been analyzed. However, also with this model, there still could be some scalability limitations when synchronizing full inventory resources in large scale networks. This scalability limitation is caused by the limited transmission capabilities of HTTP protocol. This scalability limitation should be solved at protocol level rather than data model level.

The model proposed by this document is designed to be as generic as possible so as to cover future special types of inventory objects that could be used in other technologies, that have not been identified yet. If the inventory objects were to be defined directly with fixed hierarchical relationships in the YANG model, this new type of inventory objects needs to be manually defined, which is not a backward compatible change and therefore is not an acceptable approach for implementation. With a generic model, it is only necessary to augment a new component class and extend some specific attributes for this new inventory component class, which is more flexible.

The main scope of this document is to define the generic data model, enabling a flexible and backward compatible approach for other technologies. Solution description to efficiency/scalability limitations mentioned above is considered as out-of-scope.

# Examples of Ports {#port-examples}

This appendix provides some examples of port implementations and how they can be modelled using the "ietf-network-inventory" module defined in {{nwi-yang}}.

{{fig-board}} shows an example of a single board which contains three types of port:

1. An integrated port (non-pluggable);
1. An empty port;
1. A pluggable port

~~~~ aasvg
{::include figures/board-example.txt}
~~~~
{:#fig-board title="Example of a board with different types of ports"}

## JSON Examples

This appendix contains an example of an instance data tree in JSON encoding {{?RFC7951}}, instantiating the "ietf-network-inventory" module to describe the three types of ports on a single board, as shown in {{fig-board}}.

~~~~ json
{::include-fold json/port-examples.json}
~~~~

# Example of Multi-chassis Network Elements {#multi-chassis-examples}

This appendix provides some examples of multi-chassis network elements and how they can be modelled using the "ietf-network-inventory" module defined in {{nwi-yang}}.

Multi-chassis network elements are network elements comprised of two or more chassis interconnected, in principle, with any topology.

Stacked switches are an example of multi-chassis which consist of multiple standalone switches that are interconnected through dedicated stack ports and cables and managed as a single logical unit. Stacked switches:

- are connected using a daisy-chain or a ring topology
- are managed using a single IP Address
- require synchronized software-upgrade
- use Priority/MAC-Addr(s) to decide Main/Members selection and communication.

{{fig-daisy-chain-stacked}} and {{fig-ring-stacked}} describe two examples of stacked switches with three switches (pizza boxes) connected in a daisy-chain or ring topology.

~~~~ aasvg
{::include figures/multichassis-daisy-example.txt}
~~~~
{:#fig-daisy-chain-stacked title="Example of stacked switches in a daisy chain topology"}

~~~~ aasvg
{::include figures/multichassis-ring-example.txt}
~~~~
{:#fig-ring-stacked title="Example of stacked switches in a ring topology"}

Using the base network inventory YANG data model, each stackable switch can be modelled as a chassis within the same network element, which models the stacked switches. The stack ports are modelled like other ports. The stack cables are not reported using the base network inventory YANG data model but can be reported using the passive network inventory YANG data model under definition in {{?I-D.ygb-ivy-passive-network-inventory}}.

Cascaded switches are another example of multi-chassis which consist of multiple standalone switches that are interconnected and managed as a single logical unit. Cascaded switches:

- are usually connected in a tree topology
- are managed using a single IP Address
- the root of the tree is configured as Main.

{{fig-tree-cascaded}} describes an example of cascaded switches with three chassis connected in a tree topology.

~~~~ aasvg
{::include figures/multichassis-hierarchical-example.txt}
~~~~
{:#fig-tree-cascaded title="Example of cascaded switches in a tree topology"}

Using the base network inventory YANG data model, each interconnected switch is modelled as a chassis component of the same network element. The ports used to interconnect these switches are normal (traffic) ports and modelled like other ports. The interconnecting cables are not reported using the base network inventory YANG data model but can be reported using the passive network inventory model under definition in {{?I-D.ygb-ivy-passive-network-inventory}}.

## JSON Examples

This appendix contains an example of an instance data tree in JSON encoding {{?RFC7951}}, instantiating the "ietf-network-inventory" module to describe the three examples of multi-chassis NEs, as shown in {{fig-daisy-chain-stacked}}, {{fig-ring-stacked}}, and {{fig-tree-cascaded}}.

> Note: the base inventory model allows reporting only the chassis and ports configuration. Reporting the link between the chassis of the same NE is outside the scope of the base inventory model. The YANG data model under definition in {{?I-D.ygb-ivy-passive-network-inventory}} as an augmentation of the base inventory YANG data model can be used to provide this additional information.

~~~~ json
{::include-fold json/multi-chassis-examples.json}
~~~~

# Example of Non-modular Network Elements {#non-modular-examples}

This appendix provides some examples of non-modular network elements and how they can be modelled using the "ietf-network-inventory" module defined in {{nwi-yang}}.

Non-modular network elements (also known as "pizza boxes") are network elements comprised of a single chassis as a self-contained system. A non-modular network element does not have any slots to take cards so it cannot take any field-replaceable modules other than pluggable ports.

{{fig-pizza-box}} describes an example of a pizza box with 8 ports.

~~~~ aasvg
{::include figures/pizza-box-example.txt}
~~~~
{:#fig-pizza-box title="Example of an 8 ports pizza box device"}

Using the base network inventory YANG data model a non-modular network element can be modelled as a network element containing only one chassis and ports (as child components of the chassis).

Reporting the single chassis component within a non-modular network element is required because the chassis component is the type of component which provides the physical characteristics of the network element chassis (the network element is defined just as an assembly of components) and its location, using the network inventory YANG data model under definition in {{?I-D.ietf-ivy-network-inventory-location}}.

## JSON Examples

This appendix contains an example of an instance data tree in JSON encoding {{?RFC7951}}, instantiating the "ietf-network-inventory" module to describe the pizza box example, as shown in {{fig-pizza-box}}.

~~~~ json
{::include-fold json/pizza-box-example.json}
~~~~

{: numbered="false"}

# Acknowledgments

The authors of this document would like to thank the authors of {{?I-D.ietf-teas-actn-poi-applicability}} for having identified the gap and requirements to trigger this work.

The authors of this document would like to thank
Adrian Farrel, Alexander Clemm, Brad Peters, Camilo Cardona, Daniele Ceccarelli,
Gabriele Galimberti, Jan Lindblad, Joe Clarke, Mahesh Jethanandani,
Mohamed Boucadair, Prasenjit Manna, Rob Wilton, Qin Wu, Qiufang Ma, and
Swamynathan Balasundaram for their valuable input to the technical discussions during the development of this document.

The authors would like to thank Reshad Rahman for his YANG Doctors review.

The authors would like to thank Valery Smyslov, Samier Barguil, and Elwyn Davies
for their Security Area Directorate (secdir), Operations and Management Area (OPS) Directorate (opsdir), and General Area Review Team (genart) reviews.

The authors would like to thank
Linda Dunbar and Haoyu Song
for their
Routing Area Directorate (Rtgdir) and Internet Area Directorate (Intdir)
telechat reviews.

This document was prepared using kramdown.
