Supporting Material
===================

This directory contains supporting material for the PIDINST schema.
This includes:

+ pidinst-schema-1_0.schema.json: a JSON Schema representation.

+ pidinst-schema-1_1.yaml: a LinkML representation.

+ examples: examples of serializations of instrument metedata using
  the PIDINST schema.  Examples collected so far:

  - hzb-e2.xml: the neutron diffraction beamline E2 at HZB's neutron
    source BER II (decommissioned in 2019).

  - hzb-ue52_pgm.xml, hzb-ion-trap.xml: Ion Trap, a beamline and
    corresponding experimental station at HZB's synchrotron radiation
    source BESSY II.  This example shows two separate instrument
    records that are related to each other with related identifier
    type `IsAttachedTo`.

Note that the PIDINST schema by itself only defines the properties to
represent instrument descriptions and the semantics of these
properties.  It is technology agnostic and not limited to one
particular serialization format.  The XML examples are just that:
examples that illustrate how the schema could be implemented
using XML.  The JSON Schema representation is not authoritative.
