# _Taranos:CSF_ - Domain Model Concepts

While the Taranos domain model is relatively simple, it includes a number of functional elements that should be understood in order to make the most out of its capabilities.  This document provides an overview of those elements and how they interact.

_Note:  Although the canonical method of accessing Taranos:CSF services is through the supplied RESTful web APIs, to aid understanding of the web APIs and the interactions of their primitives the author has found it useful to occasionally represent their capabilities with a simpler pseudo-code in the form of a Python-based reference API.  In the descriptions that follow this "pseudo-API" will be used when the semantics of the web APIs need to be described.  Links to appropriate references will then be provided for details regarding the actual web API implementation.  The fully functional pseudo-API Python package is available [here](https://github.com/taranos/taranoscsf-papi)._

## The Simulation
To fulfill its mission, _Taranos:CSF_ maintains a discrete event simulation composed of three conceptual stacked layers or areas of concern:

1. The highest layer is concerned with *wavefield* simulation.  A wavefield is a virtual space that simulates a physical sound pressure field and hosts user-configurable elements responsible for virtual *waveform* emission and collection.

2. The lowest layer is concerned with external *signal* collection and internal propagation. It provides the endpoints for external signal providers and is responsible for routing signals through a user-configurable graph of elements to designated *signal taps* accessible by the upper layers.

3. The third layer resides between the other two and is concerned with signal modulation. It hosts elements that can transform signals in user-configurable ways during the signal propagation and waveform generation processes. It also serves as the wavefield simulation layer's only interface to the underlying signal propagation layer.

This layered approach allows decoupling of the wavefield simulation and signal propagation concerns for efficiency and scalability purposes.  Efficiency is improved by permitting received signals to be *trapped* as early as possible in the signal propagation layer where they may be updated by even newer signals before they are actually required by the wavefield simulation.  Scalability is enhanced by allowing the default intraprocess signal propagation layer to be more easily swapped out with other higher capacity interprocess implementations.  Since the wavefield simulation layer interfaces only with the signal modulation layer for input, no changes to any of a wavefield's persisted configurations or elements would be required by such a swap.

Access to wavefield simulation layer elements is provided by the *Rendering API*.  Access to signal modulation and propagation layer elements is provided by the *Signaling API*.

## Simulation Cells
The fundamental unit of simulation and persistence in Taranos CSF is the *cell*.  Cells are containers for all objects owned by a particular *access principal* (e.g. a single user).  An access principal may own at most one cell, although it may be granted access to any number of other non-owned cells.  Destruction of a cell will result in irreversible destruction of all objects owned by it and therefore all objects owned by its access principal.

> EXPERIMENTAL: Currently [January 2018], Taranos Reference Server only supports a single implicit access principal.

> EXPERIMENTAL: Currently [January 2018], Taranos Core supports only a single default cell.

> EXPERIMENTAL: Currently [January 2018], Taranos Core supports only in-memory cell persistence.

### About simulation models
Within a cell, *models* are the next level of persistence.  They are responsible for maintaining all objects, or *model elements*, related to a particular concern.  Currently, there are two kinds of models:

- The *rendering model* is responsible for maintaining a wavefield simulation layer instance and implements the Rendering API primitives.  A default rendering model is created when a cell is created.

- The *signaling model* is responsible for maintaining instances of the signal modulation and signal propagation layers and implements the Signaling API primitives.  A default signaling model is created when a cell is created.

> Developers:  Within the source code the rendering model is referred to as the "field model" and the signaling model as the "trunk model".  The terms are interchangeable.

### About model elements, properties and propertysets
Model elements are composed of user-visible *properties*.  Properties of similar concerns are grouped together into *propertysets*.

All rendering model and signaling model elements share a propertyset named Meta which contains various existential metadata.  Some Meta properties are required by every element while others are optional.  The Meta properties are:

- Meta-key.  *Required*.  This is a server-generated non-mutable model element identifier string that serves as the principal way of identifying elements when using the APIs.  Once assigned a model element's meta-key can never be changed.  Meta-keys are typed-keys (see below).

- Meta-tag.  *Required*.  This is a client-supplied non-mutable model element identifier string.  It is required by all API calls that create new model elements by user request.  It's primary use is as a correlation identifier to allow clients to map newly created meta-keys to local object instances.  It can also be useful as a client-side "friendly key".  Once assigned a model element's meta-tag can never be changed.  All meta-tags must follow URI naming conventions and be unique within their particular element type set.

- Meta-name.  *Optional*.  This is a client-supplied mutable model element identifier string.  It is opaque to the core and can be safely used by clients for free-form application-specific "user friendly" element naming.
 
- Meta-description.  *Optional*.  This is a client-supplied mutable model element description string.  It is opaque to the core and can be safely used by clients for free-form application-specific "user friendly" element descriptions.

- Meta-badge.  *Optional*.  This is a client-supplied non-mutable model element description string.  It is opaque to the core and can be safely considered client-side free-form metadata.  Once assigned a model element's meta-badge can never be changed.  Possible uses are for advanced application-specific identification, third-party branding, client-side authentication, etc.

There are other propertysets as well.  The main ones are:

- Attrs.  These are named strings that provide client-mutable/core-non-mutable data values to model elements.  They are typically used to supply initialization or tuning values to model algorithms.

- Refs.  These are collections of meta-keys that represent the references to other elements in use by a given model element.

- State.  These are named strings that represent the active state variables of a given model element.  The mutability of these variables is model element-dependent, however they are all reportable by the APIs.

- Geo.  This includes wavefield-oriented position and rotation information and applies only to subject and probe elements.

There are a number of common operations supported by model elements.  Each element supports at least one of the operations but not all elements support all of them.  They are:

- Report.  This returns the value of the propertysets of the specified model element.  By default only Meta properties are reported.  The request can specify that other propertysets are included as well.  This operation is supported by all model elements.

- Create.  This requests that a new element be created within the specified model.  Typically it requires only Meta propertyset parameters but some model elements require additional property parameters from other propertysets.  The normal response from a successful Create operation is a Meta propertyset report of the element just created.

- Destroy.  This requests that the specified element be permanently deleted.  Typically it requires only Meta propertyset parameters.  The scope of element destruction depends on the particular model layer involved.  Refer to layer-specific documentation for details.

- Update.  This requests that the specified properties of a model element be updated with new values.  The mutable properties within a particular propertyset for a given model element are element-specific.  This operation is supported by all model elements.

- Call.  This requests that a macro operation of the element be invoked.  Macro operations simplify and optimize the API by performing tasks that would otherwise require a number of other coordinated operations.  Currently, only Emitter and Oscillator elements support Call operations.

The operations form the primary verbs of the web API primitives, however not all operations are directly supported by all elements at the API level.  In particular, Create and Destroy for some elements may be implied by Create and Destroy operations of their parent elements.  All elements, however, support at least the Report operation.  This means that at any time a client can request the complete configuration of any rendering or signaling model it has been granted access to.

### About typed-keys
Taranos CSF uses string-based keys for internal model element lookups.  Therefore the fundamental requirement of a model element key is that it be *unique*.  For privacy enhancement purposes the framework also imposes the additional requirement that a key be *non-guessable*.  To satisfy both of these requirements the framework uses UUIDs for key base values.

As it happens, the typical Taranos CSF cell configuration uses many model element keys, and UUIDs are notoriously confusing and difficult for humans to work with.  To help alleviate this problem the framework imposes a final requirement on model element keys which is they *must be suffixed by a human-relatable key-type string*.  In addition to aiding key recognition it means framework keys are effectively "key-type-safe"; a service that is expecting one type of key will reject keys of any other  type before any model element operations are attempted with them.

The format of a typed-key is:

    <UUID>~<key-type-string>

	Where <key-type-string> is one of:

        	Field Model                     Trunk Model
        	-----------                     -----------
		"f"	 -- field		"t"    -- trunk								
		"fe" -- field emitter		"si"   -- signal interface
		"fo" -- field oscillator	"sp"   -- signal port
		"s"  -- subject			"ss"   -- signal source
		"se" -- subject emitter		"sk"   -- signal sink
		"so" -- subject oscillator	"sl"   -- signal link
		"p"  -- probe			"st"   -- signal tap
		"pc" -- probe collector		"sss"  -- signal multisplitter
		"pe" -- probe emitter		"skm"  -- signal multimixer
		"po" -- probe oscillator	"smi"  -- signal input (modulator)
						"smb"  -- signal bridge (modulator)
						"smo"  -- signal output (modulator)
						"smf"  -- signal multifilter (modulator)
						"smm"  -- signal multimeter (modulator)
						"smpe" -- emitter patch (modulator)
						"smpo" -- oscillator patch (modulator)

## Rendering Model/Simulation Layer

### About *Wavefields*, *Waveforms* and *Wavesets*
The highest-level concern of the Taranos framework is modeling wavefields and the waveforms within them.

A **wavefield** is a simulation of a physical sound pressure field of practically unlimited size. Modeling a sound pressure field in this manner, as opposed to some other kind of field or no field at all, accomplishes a few useful things:

- It provides a spatial medium in which to model meaningful signal directionality and distance-based signal magnitude attenuation.

- It provides a useful conceptual analogy that is rooted in real-world physics as well as daily human experience.

- It has the potential to provide a direct analogy for real-world sonification experiments that involve the distribution of sound emitting components over a wide area. 

Wavefields come in a choice of geometries.  The geometry essentially influences how the wavefield model interprets positional coordinates and thus how distance-based loudness attenuation is calculated.

Wavefield coordinates use axis values in the real number range -1.0 to 1.0 inclusive where 0.0 is the origin of the axis.  For example, for a wavefield with a 2D geometry the "center" of the field would be coordinates {0.0, 0.0}.  Client applications are free to use whatever coordinate systems they desire but they must be normalized to this standard range for use with the Taranos APIs.

The choice of wavefield geometry should be consistent with client application expectations.  Currently there are two options:

- 2S = "2-dimensional, spherical".  This is the default geometry if one is not specified.  In this geometry, the wavefield is modeled as a sphere and subjects and probes occupy points on its surface.  Positional coordinates are interpreted as latitude/longitude pairs where {0.0, 0.0} can be considered the intersection of the wavefield's equator and prime meridian and where positive values are "north" or "east" respectively.  A spherical geometry has the following useful characteristics:

	- It is finite yet unbounded.  Subjects and probes in constant linear motion can be modeled without concern that they may exit the extents of the wavefield.
	
	- No subject or probe can be farther from each other than the wavefield's configured antipode distance, providing predictable waveform detection limits.
	
	- Spherical surfaces tend to provide more practical projections onto 2-dimensional graphics planes than do planar surfaces of the same surface area due to the latter's requirement of more frequent panning and zooming to observe the entire field. This is relevant only to rendering clients with graphical user interfaces.

- 2P = "2-dimensional, planar".  In this geometry, subjects and probes occupy points on the surface of a bounded Euclidean plane.  Positional coordinates are interpreted as x/y pairs where {0.0, 0.0} is the center of the plane.  The antipode distance specifies the width/height of the plane.  Planar geometry has the following notable characteristics:

	- Possibly easier to conceptualize than spherical.
	
	- Simplest in terms of mapping coordinates to known distances.  For instance, in a plane configured with an antipode distance of 2000 meters, coordinate {0.5, 0} maps to 500 meters to the north of the center.
	
	- Preferred when mapping the Taranos geometry to other external bound Euclidean coordinate spaces.

Wavefields have a number of creation-time properties.  They are:

*attrs propertyset*

- acoustic_c = Simulated speed of a wavefield pressure wave in m/s.  The default value is 343, the speed of sound in air at 20 degrees celsius.  *Note: Currently this value is only used by the sound pressure level calculation.  Wave propagation delays are not modeled at this time.*

- acoustic_rho = Simulated density of the wavefield medium in kg/m^3.  The default value is 1.204, the density of air at 20 degrees celsius.
  
- antipode_distance = Distance to the farthest possible point from any other point in the field geometry in m.  In the 2S geometry this is the length of the longest possible geodesic.  In the 2P geometry it is effectively the width of the field (although that is actually less than the true farthest distance between two points located in extreme corners).

- geometry = The geometry of the field for the purposes of distance calculations.  See the geometry discription above.

*refs propertyset*

- trunk_key = The key of the signal trunk to be associated with wavefield if different than the default trunk.

Below is a pseudo-API example of wavefield creation:

	# Make a planar field tagged MyField with an antipode distance of 200 meters and then fetch its key:  
	field_report = create_field(tag='MyField', antipode_distance=200, geometry='2P')
	field_key = field_report['m']['k']
   
>Note:  The author currently knows of no practical uses for the acoustic\_c and acoustic\_rho properties other than perhaps educational demonstrations. They are required by the more accurate of the two underlying loudness quality calculations and were thus easy to expose to users.  Wave propagation delays related to acoustic_c might make for an interesting new information conveyance dimension (think submarine sonar pings), but that is a challenge for a future release.

A **waveform** is an abstract element within the wavefield model that represents an instance of a virtual sound.  They are different from other model elements in that their existence is represented only by instances of waveform reports.  (I.e. they have no typed-keys to reference.)  It is possible and quite likely that no two waveform reports representing the same virtual sound emission will be the same since emitter-collector distances and collector lobes are factors of the waveform report calculation.

Within a waveform report the characteristics of a waveform are represented by **waveform qualities**.  They are:

- *Loudness* - the apparent amplitude of the virtual sound from the collector's perspective.  It is normally reported in decibel (dB) units in the continuous range of 0 dB to approximately 130 dB.

> Note:  The maximum reporting loudness, approximately 130 dB, is the upper limit of normal (safe) human experience and a common upper limit among commercial SPL measuring devices.

- *Pitch* - the apparent frequency of the virtual sound.  It is normally reported in Hertz (Hz) units in the continuous linear range of 0 Hz to 12,544 Hz inclusive.  It is important to understand that while the pitch space is reported in concrete units it is essentially an abstract quantity.  Rendering clients can and in fact are encouraged to transpose the reported pitch values into a range that yields the desired user experience. 

> Note:  The reported pitch space is aligned with the MIDI Tuning Standard (MTS) as published by the MIDI Manufacturers Association.

- *Period* - The minimum time interval of a periodic virtual sound.  It is a discrete quantity normally reported as seconds in the exponential range of 2^0 (1) to 2^15 (32,768) inclusive.

- *Shape* - This is an abstract discrete quantity that represents the apparent waveform shape of the virtual sound.  For instance, a given value might represent a waveform shape as basic as a triangle wave or as complex as a sampled wavetable or a waveform-generating algorithm.  It is reported as an integer in the linear range of 0 to 15 inclusive and is expected to have meaning relative to its associated waveset (see below).

- *Tone* - This is another abstract discrete quantity that represents a variation of the specified shape.  It could be used for example to indicate a specific filter or effect which should be applied to the rendered waveform sound.  It is reported as an integer in the linear range of 0 to 15 inclusive and like shape is expected to have meaning relative to its associated waveset (see below).

The effective loudness quality is equivalent to the waveform's virtual sound pressure level as detected by the reporting collector.  It is determined by modeling acoustic attenuation within the wavefield according to the following formula:

    SPL = sound pressure level (dB) = 20 × log(p / p0)

    where:
    	p = sound pressure (Pa) = √(J × Z)
    	J = sound intensity (W/m^2) = P × a / A
		P = sound power (W) = W / t
		W = sound energy (J) = 10^(SWL / 10 - 12)
		SWL = sound power level (dB); determined by simulation
		t = sample time (s) = 1
		a = collector surface area (m^2) = 1; by default, tunable by user
		A = sound pressure wave surface area (m^2) = 4π × r^2
		r = distance between emitter and collector (m); determined by simulation
    	Z = acoustic impedence (N × s/m^3) = ρ × c
		ρ (rho) = air density (kg/m^3) = 1.204; by default, tunable by user
		c = speed of sound (m/s) = 343; by default, tunable by user
    	p0 = sound pressure reference (Pa) = 2 × 10^-5

	The tunable values have the following other aliases within code and documentation:
		acoustic_a = a (collector surface area)
		acoustic_rho = ρ (rho; air density)
		acoustic_c = c (speed of sound)

If, however, the user has provided no explicit value for the acoustic\_a property of the reporting sampler or collector then the sound pressure level is instead approximated using the following more compute-efficient formula:

    SPL = sound pressure level (dB) = SWL - 10 × log(4π × r^2)

    where:
		SWL = sound power level (dB); determined by simulation
		r = distance between emitter and collector (m); determined by simulation

Below is a pseudo-API example of simple wavefield reporting:

    # Extract the qualities of the waveform emitted from the nearest detectable oscillator to
	# wavefield position {0, 0} using a sampler with a half-size collector area:
	waveform_reports = report_waveforms(field_key=my_field_key, position=[0.0, 0.0], acoustic_a=0.5)
    nearest_waveform_report = waveform_reports[0]
    loudness = nearest_waveform_report ['q']['l']
    pitch = nearest_waveform_report ['q']['p']
    period = nearest_waveform_report ['q']['r']
    shape = nearest_waveform_report ['q']['s']
    tone = nearest_waveform_report ['q']['t']


A **waveset** is not a model element but rather a reference to foreign data whose implementation is the responsibility of rendering clients.  They are represented by *waveset identifier* strings within waveform reports and it is expected that a waveset adds sound performance context to the reported values of the *shape* and *tone* waveform qualities.  For example, a waveset identifier may identify the filename of an audio wavetable bundle where the shape quality represents an index to a particular wavetable and the tone quality represents a particular performance filter or effect to apply to it.

### About *Subjects*, *Emitters*, and *Oscillators*
A **subject** is a persistent element within a wavefield that has position and rotation states and serves as a container for emitters.  Subjects may be freely moved and rotated within the wavefield using subject update API calls.  This is the only way that emitters may be moved within a wavefield.

When a subject is created it automatically contains a newly created default emitter that is configured with a default emitter patch if one is not specified by the subject's constructor.  Additional emitters may be attached to an existing subject as desired.

Below is a pseudo-API example of subject creation:

	# Create a subject at wavefield coordinates {-0.15, 0.9} named "GOOG" with a default emitter:
	subject_report = create_subject(field_key=my_field_key,
                                    tag='share_goog',
                                    name='GOOG',
                                    position=[-0.15, 0.9])
	share_goog_key = subject_report['m']['k']

An **emitter** is an element that transforms its associated signal propagation layer input into power levels which are then channeled to its contained oscillators.

An emitter must be associated with either a subject (*subject emitter*), a probe (*probe emitter*), or a wavefield (*field emitter*).  Subject emitters and probe emitters inherit the position and rotation states of their parents.  Field emitters have no associated position or rotation.

Every emitter has an associated signal modulator as its signal input.  The modulator can be specified at emitter creation time via its constructor, otherwise a dedicated signal input modulator will be created and assigned automatically.

The manner in which signal inputs are channeled to contained oscillators is determined by an emitter's associated *emitter patch*.  (See the emitter patch description below for details.)  If an emitter patch definition is not provided by the emitter's constructor then a default patch definition is assigned.

When an emitter is created it automatically creates a default oscillator that may also be configured via the emitter patch.

Below is a pseudo-API example of an additional emitter being created as a child of the subject created above:

	# Create an additional subject emmitter for the previous subject and using the default emitter patch:
    emitter_report = create_subject_emitter(field_key=my_field_key,
                                            subject_key=share_goog_key,
                                            tag='GOOGPriceFollowing')
	goog_price_key = emitter_report['m']['k']

An **oscillator** is an element that transforms the power level channeled to it by its associated emitter into a virtual waveform emission.  It can be thought of as the equivalent of a physical sound output transducer.

As with emitters, an oscillator must be associated with either a subject (*subject oscillator* via a subject emitter), a probe (*probe oscillator* via a probe emitter) or a wavefield (*field oscillator* via a field emitter).  Subject oscillators and probe oscillators model point sources of waveform emissions that are subject to distance-based loudness attenuation.  Field oscillators, on the other hand, model wavefield-wide ambient sources of emissions that are not subject to distance-based attenuation.

The manner in which an oscillator's input power level is transformed into waveform qualities is determined by the oscillator's associated *oscillator patch*.  (See the oscillator patch description below for details.)  If an oscillator patch definition is not provided by the emitter patch of its parent emitter then a default patch definition is assigned.

### About *Probes*, *Collectors*, *Lobes* and *Samplers* ###
Similar in function to the subject, a **probe** is a persistent element within a wavefield that has position and rotation states and serves as a container for collectors primarily but it may also contain emitters.  As with subjects, probes may be freely moved and rotated within the wavefield using probe update API calls.

When a probe is created it automatically contains a newly created default collector.  Additional collectors as well as emitters may be attached to an existing probe as desired.

Below is a pseudo-API example of probe creation:

	# Create a probe at {0, 0} intended for public use (its key will be openly published by the user).
	# Set the default collector's acoustic_a property (collector surface area) to 1.5 m^2 for increased gain.
    probe_report = create_probe(field_key=my_field_key, tag='PublicListener', acoustic_a=1.5)
    public_probe_key = probe_report['m']['k']

A **collector** models an instance of a listener within the wavefield.  It can be thought of as the equivalent of a physical sound input transducer.  Only probes may contain collectors.

Collectors have three primary attributes:

- *acoustic_a* - This is the surface area of the collector in square meters (m^2).  The default value is 1.  Higher values increase the effective gain of the collector and lower values decrease it.

- *distance threshold* - This is the distance beyond which the output of oscillators will be ignored.  It can be used to cull the size of waveform reports for transmission efficiency purposes.
 
- *loudness threshold* - This is the minimum loudness below which the output of oscillators will be ignored.  Like the distance threshold it can be used to cull the size of waveform reports to improve their efficiency.

Every collector has a **lobe** of detection which provides a distance and direction based pattern of sound attentuation.  This is equivalent to real-world microphone [pick-up patterns](https://en.wikipedia.org/wiki/Microphone#Polar_patterns).  By default a collector has an "open" lobe, meaning it has omni-directional gain with zero lobe trim (zero attenuation).  A lobe can be shaped based on range trim and bearing trim.  Range trim determines sound attenuation as a function of collector-emitter distance.  Bearing trim determines attenuation as a function of angular distance between the collector's forward axis and an emitter's bearing.  Both can be used simultaneously if desired.

The purpose of lobes are to fine-tune collector detection patterns in cell configurations that contain many dispersed emitters.  In addition to reducing the size of waveform reports it allows the user to define geometrical separations of concern within the wavefield.

A **sampler** models a transient probe that exists only for the duration of the associated service call.  It can be used to easily sample the wavefield for waveforms detectable at a given point without the overhead of a persistent probe and collector.  However that convenience comes at a cost; since samplers have no associated typed-keys their waveform reports cannot be shared by multiple service accessors as reports of probes can be.

### About rendering model element destruction
The rendering model elements are arranged in a containment tree relationship with the field at the root:

    Field -+- Field Emitters*@ --- Field Oscillators*@
           |
           +- Subjects --- Subject Emitters*@ --- Subject Oscillators*@
           |
           +- Probes -+- Probe Collectors*
                      |
                      +- Probe Emitters@ --- Probe Oscillators*@

	* = May be a default child element that cannot be independently destroyed
	@ = May have associated signaling model elements

It follows that destroying an element which is at the root of a sub-branch also destroys the elements of the sub-branch.  For example, destroying a subject element will also destroy all of its contained emitter elements which in turn will destroy all of their contained oscillator elements.  Generally this is the case, but there are a few exceptions:

- Every field has a default emitter that cannot be independently destroyed.
- Every subject has a default emitter that cannot be independently destroyed.
- Every emitter has a default oscillator that cannot be independently destroyed.
- Every probe has a default collector that cannot be independently destroyed.

These default child elements can only be destroyed by destroying their parent elements.

It is also the case that some rendering model elements have associated elements within the underlying signaling model.  In particular, emitters (emitter patches and signal modulators) and oscillators (oscillator patches).  Unlike the rendering model, the signaling model elements are arranged in a directed graph relationship with somewhat more complicated interdependencies.  Because of this, when destroying rendering model elements it may not always be desirable to destroy their associated signaling model elements.

Therefore, when calling a rendering model service that destroys a rendering model element, the user may specify the scope of the destruction operation.  The choices are:

- *Shallow* - Only the specified rendering model elements and their contained rendering model elements will be destroyed.

- *Deep* - The specified rendering model elements, their contained rendering model elements, and any associated signaling model elements (according to the rules of kill-propagation -- see below) will be destroyed.

## Signaling Model/Propagation Layer

> Coming soon...

### About *Interfaces* and *Ports*

> Coming soon...

### About *Sources*, *Sinks*, *Links*, and *Taps*

> Coming soon...

### About *MultiMixers* and *MultiSplitters*

> Coming soon...

### About propagation layer model element destruction

> Coming soon...

## Signaling Model/Modulation Layer

> Coming soon...

### About *Emitter Patches*, *Oscillator Patches*, *Channels*, and *Envelopes*

> Coming soon...

### About *Inputs*, *Bridges*, and *Outputs*

> Coming soon...

### About *MultiFilters*

> Coming soon...

### About *MultiMeters*

> Coming soon...

### About modulation layer model element destruction

> Coming soon...
