# Design notes

AI-generated design suggestions (Microsoft Copilot) that informed the prototype. Kept for reference; not authoritative.

. First decide what each small cube means

The most important design decision is the unit represented by one small cube, or voxel. There are two defensible models.

Model A: a species occurrence cube

This is closest to your colleague’s concept:

X-axis: east-west location
Y-axis: north-south location
Z-axis: time, for example five decades
Colour: the species’ occurrence or change at that place and time

This works particularly well for telling the story of one species, or a tightly defined species assemblage, moving, contracting or expanding through space and time.

However, occurrence should not be treated as a simple present/absent measurement when using citizen-science records. Failure to record a species does not necessarily mean absence. Relevant states might therefore be:

Recorded present
Probably present, based on a model
Surveyed but not detected
No adequate survey
Outside the species’ plausible range

This cube would be excellent for illustrating range contraction, colonisation, northward movement or fragmented populations. It would not, by itself, reproduce the headline indicators in State of Nature 2023, because those indicators aggregate trends across hundreds or thousands of species.

Model B: a State of Nature “change cube”

For reproducing the report more directly, I recommend:

X-axis: species or functional group
Y-axis: geography or habitat
Z-axis: time period
Colour: category of change

For example:

Dimension	Possible categories
Species group	Birds, mammals, butterflies, moths, plants
Geography	UK, England, Scotland, Wales, Northern Ireland
Time	1970s, 1980s, 1990s, 2000s, 2010s
Cube colour	Strong increase to strong decrease

This is no longer a literal map, but it is much closer to a physical multidimensional data cube and makes comparison between groups, places and periods possible.

2. Use the report’s five trend categories

The report already provides an excellent categorical scheme:

Strong increase
Moderate increase
Little change
Moderate decrease
Strong decrease

These categories are based on annual rates of change. Strong increases and decreases correspond approximately to a doubling or halving over 25 years; moderate categories represent smaller but still substantial changes. Importantly, these classifications concern the magnitude of estimated change, not necessarily its statistical significance.

I would use a restrained, colour-blind-aware diverging scale:

Dark blue or teal: strong increase
Light blue or teal: moderate increase
Light neutral grey or cream: little change
Orange: moderate decrease
Dark reddish-purple: strong decrease
Hatched, transparent or charcoal: insufficient data

Avoid bright green versus red as the only distinction. It is inaccessible to some viewers and makes “increase” appear inherently good, which is not always ecologically correct. For example, an increase in a non-native species or a pollution-tolerant generalist may not be positive.

Although people can technically distinguish more categories, five ordered colours is a sensible upper limit for rapid interpretation. A sixth state is acceptable for missing data if it is encoded differently, such as grey, transparency or hatching, rather than appearing to be another point on the ecological scale.

3. Do not mix abundance, distribution and extinction risk

The report’s three main measures are:

Abundance: change in numbers of individuals
Distribution: change in the proportion or number of occupied sites
Extinction risk: Red List assessment

These are related but not interchangeable. A species may occur in approximately the same number of places while becoming much less abundant within those places. Conversely, its range may expand while populations remain sparse. The report explicitly notes that abundance changes are often detected earlier and can be larger than distribution changes.

Therefore, I would create three companion cubes, or allow an interactive version to switch between three modes:

Abundance cube
Distribution or occupancy cube
Extinction-risk cube

Do not use one colour to combine all three into a single “biodiversity condition” score unless a clearly documented composite methodology has been agreed.

4. A practical first prototype

I would start with a 5 × 5 × 5 cube containing 125 voxels.

Suggested prototype
X-axis: five broad groups
 Birds, mammals, butterflies, moths, other invertebrates
Y-axis: five geographic areas
 England, Scotland, Wales, Northern Ireland, UK
Z-axis: five time slices
 1970s, 1980s, 1990s, 2000s, 2010-2020
Colour: five abundance or distribution trend categories

This would be a demonstration rather than a fully faithful statistical product, because the report’s time series do not all begin in 1970 and Northern Ireland has less complete coverage. Those unavailable combinations should be shown explicitly as insufficient data, not interpolated or treated as “little change.” The report itself cautions that country indicators cover different periods and numbers of species.

A more ecologically coherent first version could focus only on terrestrial and freshwater abundance:

Birds
Butterflies
Moths
Mammals
A fifth category for all covered taxa together

The report’s UK abundance indicator covers 753 terrestrial and freshwater species and reports a 19% average decline since 1970. Distribution indicators cover a much wider taxonomic range, but they measure a different phenomenon.

5. A useful freshwater and citizen-science version

Given your experience, a particularly compelling demonstrator would focus on freshwater ecological functions rather than attempting all biodiversity:

Pollination
Pest control
Freshwater nutrient cycling
Freshwater vertebrates
Riparian or wetland plants

The report found that species contributing to freshwater nutrient cycling, including mayflies, caddisflies, dragonflies and stoneflies, initially declined and subsequently recovered strongly on average. However, it also warns that serious pollution pressures remain and that average recovery can conceal variation between species and places.

A cube could show:

X/Y: catchments or 10 km grid cells
Z: five time periods
Colour: local distribution trend category
Transparency: recording completeness
Small marker or texture: whether evidence comes principally from structured monitoring or opportunistic recording

That final distinction is valuable because the report relies heavily on volunteers but also documents uneven geographical and taxonomic coverage. It estimates that only around half of existing biodiversity data is accessible, and notes biases towards well-recorded places, common species and relatively data-rich groups.

6. Important visual-design safeguards
Make the axes physically obvious

Each face needs a persistent title and direction:

Where
When
What species group

A cube without strongly labelled axes will look engaging but may be interpreted as decorative rather than informational.

Provide a two-dimensional companion view

Occlusion is the main weakness of 3D cubes. Internal cells cannot be inspected easily. Accompany the cube with one of:

removable time layers;
an exploded view;
a sequence of five 2D slices;
a rotating digital version;
a cutaway corner;
interactive filtering.

The 2D slices should be the authoritative analytical view; the cube is the memorable communication device.

Size should not encode a second variable

Keep all voxels the same size. Trying to use cube size for abundance, colour for trend and position for space-time would make comparisons difficult and distort the larger cube.

Show uncertainty separately

Do not add another five-colour scale for uncertainty. Use:

opacity;
border thickness;
texture;
a small dot;
or a separate companion layer.

For a physical installation, a translucent cube could indicate uncertain estimates and an empty wireframe position could indicate no adequate data.

Avoid implying causation

The cube can show where and when change occurred, but not by itself that agriculture, pollution, climate change or conservation caused that change. Pressures and interventions should appear in an adjacent timeline, annotation panel or selectively highlighted case study.

7. My recommended design direction

I would develop the idea as a small family of cubes, not one universal cube:

Occurrence cube: one species through mapped space and time.
Community-change cube: taxonomic or functional groups by region and period.
Evidence cube: recording coverage and confidence, making volunteer contribution and data gaps visible.

The first public-facing prototype should probably use the report’s five trend categories and a 5 × 5 × 5 structure. It will be intelligible, traceable to the report and sufficiently simple to test with non-specialists. Then test whether people can answer three questions without explanation:

Which groups or regions are declining?
When did the main changes occur?
Where is evidence insufficient?

If users cannot answer those questions in roughly 20-30 seconds, simplify the dimensions or reduce the number of colours.