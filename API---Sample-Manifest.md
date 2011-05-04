# API - Sample manifest
The following documents the sample manifest API, through which samples are registered with the system.  The idea behind the manifests is that the Sanger Institute pre-generates a manifest, prints labels on the tubes or plates, and then ships them to a supplier; the supplier then fills the containers with their samples, fills the details of these samples in the manifest, and sends both of them back to the institute; once received, the sample manifest is uploaded to the system, updating the details of the samples within Sequencescape, and the physical samples are processed by the receiving laboratory.

So the API follows the same flow, in that you:

1. Create a manifest with "blank" information
2. Update the manifest with the correct information

Printing the labels is left to the client application.

## Pre-requisites
In order to create a sample manifest the client application needs several pieces of information:

* A study, identified by a UUID, through which to create the manifest
* A supplier, identified by a UUID, that will be supplying the samples
* Whether to create a tube or plate manifest
* The number of containers that will be registered (plates are assumed to have 96 wells)

The first two pieces of information can be obtained through the API itself by accessing the appropriate resources, either through searches or by iterating over all records to identify the specific ones required.  Once the UUIDs have been obtained they can be safely stored as these will not change.

## Creating a sample manifest
*coming soon*

## Updating a sample manifest
*coming soon*