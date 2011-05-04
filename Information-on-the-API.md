# Information on the API
##History
*coming soon*

## Philosophy
The API that Sequencescape is moving towards is intended to be fully [[RESTful|http://en.wikipedia.org/wiki/Representational_State_Transfer]]: not only is it CRUD based through the HTTP POST, GET, PUT and DELETE verbs, it also returns URLs in the JSON responses that client applications must used.  URLs are referenced through actions and these are standardised in the majority of cases, and documented where they differ.  For instance:

* an HTTP GET of a *read* action URL will return the JSON for that resource
* a *create* action means that an HTTP POST to the URL for that action will create something
* an *update* action means an HTTP PUT to the URL will update the resource
* *delete* implies an HTTP DELETE will delete the resource at the URL

The documentation in this wiki will often refer to these actions and it is important that the reader understands that the URLs that may be presented here are not necessarily those that will appear in a production environment: **code to use the actions in the JSON, rather than generating URLs based on what you may read here**.

There are only two exceptions to this rule:

1. The root URL for the API is `/api/1/` and an HTTP GET will return a JSON body that tells the client application what it can do, through other actions.
2. Any accessible resource is identifiable through a UUID.  If the resource has a UUID of `11111111-2222-3333-4444-555555555555` then the API guarantees that an HTTP GET of `/api/1/11111111-2222-3333-4444-555555555555` will respond the with the JSON for that resource.

In other words: a client can discover everything that it is allowed access to, along with everything it can actually do, by knowing only the root URL.

## Code
The code for the API is built upon Rails Metal, specifically it is built upon a Sinatra application running inside Rails.  All of the code for the API can be found under [[app/api|https://github.com/sanger/sequencescape/tree/production/app/api]] and it is broken up as follows:

* [[app/api/core|https://github.com/sanger/sequencescape/tree/production/app/api/core]] is the core of the API code.
* [[app/api/io|https://github.com/sanger/sequencescape/tree/production/app/api/io]] contains classes for converting a model instance to and from JSON.
* [[app/api/endpoints|https://github.com/sanger/sequencescape/tree/production/app/api/endpoints]] holds the code that deals with the client interactions.
* [[app/api/model_extensions|https://github.com/sanger/sequencescape/tree/production/app/api/model_extensions]] is currently being used to contain modules that are included into models to support the API requirements.

In general developers will only need to worry about `app/api/io` and `app/api/endpoints`.  The code in `api/api/model_extensions` will slowly disappear over time as much of the core of Sequencescape is refactored.

### Generator
To aid in rapid development a generator is included that can be used to create endpoints and I/O classes for models.  It can be executed thus:

    ./script/generate api <model> [create] [update]

If `create` is passed as an option then the ability to create resources of the specified model will be added; equally `update` will cause update code to be added to the endpoint.  Note that both of these assume that the model behaves in the standard manner: `create` assumes it responds to `create!`, `update` will use `update_attributes!`.

The generator will automatically populate the I/O class with a mapping for attributes of the model, and the associations will be included in the generated endpoint code.  Developers are advised to review this generated code and remove any of it that is unnecessary.

Developers are **strongly advised** not to provide create and update functionality unless it is absolutely necessary.  The API is designed to be extremely locked down and care should be taken in what destructive actions clients can do.

Also, please note that although you can generate API endpoints and I/O classes for any model there is a question of whether you should.  Try to look at the context something is happening in to see whether the API interface should be on a higher level model, rather than some of the low level ones.  In particular, the following are **specifically excluded** from being exposed in the API:

* Join models, like [[AssetLink|https://github.com/sanger/sequencescape/blob/next_release/app/models/asset_link.rb]], as these are typically incidental and of absolutely no use to end-users.  The advice is to look as to whether they these models carry information and if that should be presented as part of the JSON directly.
* [[Well|https://github.com/sanger/sequencescape/blob/next_release/app/models/well.rb]], which is really a location on a [[Plate|https://github.com/sanger/sequencescape/blob/next_release/app/models/well.rb]].  Reference to `well` in the JSON should be avoided wherever possible as this model is due to be hidden from the JSON altogether (yes, it does have an API endpoint at the moment but this is going to be removed!).

### I/O
Classes under [[app/api/io|https://github.com/sanger/sequencescape/tree/production/app/api/io]] are responsible for marshaling a resource to and from JSON.  They are separate from the model implementation only because the relevant ActiveRecord models methods are in use for a legacy API provided by sequencescape.

There are two "sections" to an I/O class:

* A number of setup method calls that define what model is being dealt with and how to load it appropriately for marshaling
* A description of the model to JSON attribute mappings

Probably the most unfamiliar looking bit of this is the mapping of attributes through the `define_attribute_and_json_mapping` method call.  If properly formatted a typical line in this text block looks like this:

    model_attribute operator json_attribute

The `operator` describes the mapping:

* `=>` means that the specified model attribute is output as the corresponding JSON attribute
* `<=` means the model attribute is input from the JSON attribute
* `<=>` means that the model attribute can be output to, and input from, the JSON attribute

Developers are **strongly advised** to use only the output operator (`=>`) as, in most cases, the resources will be read-only.

The "proper formatting" for this is such that the `=` of all operators is aligned, that the `model_attribute` is right aligned, and the `json_attribute` is left aligned.  It makes it easier to scan the output and input fields which is more common that identifying what attributes are being used.  A good example of proper formatting can be found in [[app/api/io/request.rb|https://github.com/sanger/sequencescape/blob/next_release/app/api/io/request.rb]].

It is rarely necessary, but sometimes imposed by the model, to map one JSON attribute to different model attributes on output and input.  This can be achieved with the following mappings:

    output_model_attribute  => json_attribute
     input_model_attribute <=  json_attribute

In effect the JSON attribute `json_attribute` will be generated from the contents of `output_model_attribute` and will be used to assign values to `input_model_attribute`.

Both the `model_attribute` and `json_attribute` can be "dotted"; in other words a mapping of `some_association.field => container.key` means that the JSON would look like this:

    {
      "container": {
        "key": ...value from some_association.field call on the resource ...
      }
    }

Output of associations is typically handled by the endpoint for a model.  

Associations of a model that can be updated from the JSON must be specified in the I/O attribute mappings as the core of the API assumes all resources are read-only.  However, output associations are handled by the endpoint for the model unless they are to be inlined within the JSON, in which case specify them as output attributes.  As an example, if you had a model defined like this:

    class MyModel < ActiveRecord::Base
      has_many :others
      has_many :of_them_too
    end

And the following I/O mapping:

         others <=  json.others
    of_them_too  => json.of_them_too

Then the JSON attribute `json.others` is assumed to be an array of UUIDs that are mapped to models that exist and are assigned to the `others` association.  However, the `others` association may not be present in the JSON as that is defined by the endpoint.

The `of_them_too` association is output as inlined records in the JSON element `json.of_them_too` and cannot be updated.

### Endpoints
*coming soon*
