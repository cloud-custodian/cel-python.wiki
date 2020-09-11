# Problem

When using CEL filters, there will be no unique `Filter` subclass instances embedded in a policy. All unique processing for a specialized filter needs to be refactored.

Instead of specialized `Filter` subclass, the `FilterCEL` class will be used.

# Examples

For two examples of the consequences of this, consider `type: image-age` and `type: metrics` filters.

-   `image-age`.
    The description of an AWS EC2 instance has an image identifier, but no details on the image.
    The C7N `ImageAge` subclass of the `Filter` class queries image information for an
    EC2 instance to locate the image creation date. The processing gathers additional information
    not directly part of the resource description.

-   `metrics`.
    A number of AWS resources have CloudWatch metrics.
    The C7N `Metrics` subclass of the `Filter` class queries the metrics statistics for all available resources,
    then applies the filter rule to all of the responses.

In both cases, a subclass of the `Filter` class defines the additional processing.

When using CEL filters, there will be no unique `Filter` subclass instances.

The processing must be refactored into the policy object as a plug-in `Access` strategy object.

For resource types with Images, an `ImageAccess` strategy must be built when the `Policy` instance is created. 

For resource types that can provide CloudWatch Statistics, a `MetricsAccess` strategy must be built when the `Policy` instance is created. 

Initially, it appears that Config, Health, KMS, Revisions, and VPC's all require supplemental access.

# Action

Define `Access` class hierarchy to capture (and cache) this additional data. 

Refactor the `Policy` loading to inject `Action` strategy objects as needed. 

Refactor all of the specialized filters to refer to the `Policy` access objects rather than rely on their own internal processing.  This will eliminate all uses of `local_session` outside the `Policy` class itself.

