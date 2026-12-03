---
title: "Topic Overview: AI Data Centers"
author:
  - "Ben Cottier"
  - "Yafah Edelman"
source_url: "https://epoch.ai/publications/what-you-need-to-know-about-ai-data-centers"
published: 2025-11-04
created: 2026-12-01
accessed: 2026-12-01
llm-review:
  date: 2026-12-01
  model: "opus"
  version: "article-qc-v1.5"
  source:
    fetched: 2026-12-01
    kind: "live"
description: "AI companies are planning a buildout of data centers that will rank among the largest infrastructure projects in history. We examine their power demands, what makes AI data centers special, and what all this means for AI policy and the future of AI."
tags:
  - "article-importer"
---

%%
Add discussion note here:

...

%%

## Introduction ^introduction

It’s difficult to appreciate the historic scale of AI data centers. They represent some of the largest infrastructure projects humanity has ever created.

To get a sense of the scale, consider that OpenAI’s Stargate Abilene data center will [need](https://epoch.ai/data/ai-data-centers/directory/openai-stargate-abilene):

-   Enough electricity to serve the population of Seattle[^note-1]
-   More than 250× the computing power of the supercomputer that trained GPT-4[^note-2]
-   A plot of land larger than 450 soccer fields[^note-3]
-   $32 billion in construction and IT equipment costs
-   A few thousand construction workers[^note-4]
-   Around two years for construction[^note-5]

And that’s just a small part of the picture. Companies are currently building many other data centers like Stargate Abilene.[^note-6] By the end of 2027, AI data centers could collectively see hundreds of billions in investment — rivalling the Apollo program and Manhattan Project.

This raises many questions, such as:

-   Why do we need these huge data centers?
-   What makes them so exceptional as infrastructure projects?
-   Where are people building them?
-   How will we get the power to run them?
-   And what does this all mean for the climate, AI policy, and the future of AI?

We examine each of these questions below.

## Power – the most important thing to know about an AI data center ^power-the-most-important

### Power determines where AI data centers are built ^power-determines-where-ai

An AI data center is just a group of buildings stuffed with computers to train and run AI systems. What makes them unique is that they need to be huge to help support AI’s massive demand for computational resources — often just called “compute”. If you could somehow train xAI’s Grok 4 on a 2024 [iPad Pro](https://www.apple.com/newsroom/2024/05/apple-unveils-stunning-new-ipad-pro-with-m4-chip-and-apple-pencil-pro/), it’d take you several hundred thousand years to finish.[^note-7] And the compute used to train frontier AI models grows at around [5× per year](https://epoch.ai/trends).

With so much compute, AI data centers need a ton of power. This means most AI data centers will be built in the handful of countries able to provide that power — at least over the next few years.

How much power are we really talking about? In the US, AI data centers will collectively need [around 20 to 30 gigawatts (GW) of power by late 2027](https://epoch.ai/publications/power-demands-of-frontier-ai-training). To put this in perspective, 30 GW is about 5% of US average current power generation capacity and 2.5% of China’s — large but manageable fractions of these large grids.

In most other countries, 30 GW would make up an unsustainably large fraction of total power. It would be around 25% of power generation capacity in Japan, 50% in France, and 90% in the UK.[^note-8] This doesn’t stop these other countries from building out a few gigawatt-scale data centers or hosting frontier labs,[^note-9] and they may be able to grow their aggregate power supplies. But meeting AI’s power demands will likely be easier in China and the US.

Power demand also constrains where gigawatt-scale data centers can be built within a country. In the US, companies are [planning to build](https://epoch-website--data-centers-dp-ksrfypmr.web.app/data/data-centers/satellite-explorer) these facilities in states like Texas, which have abundant natural gas and less regulatory “red tape”. This makes it easier to bring gigawatts of power to a single location.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/cottier-topic-overview-ai-data-centers-img1-a88708ba.png)

Some of the most compute-intensive AI data centers in the US are planned to be built in the Midwest and the Southern US, where power is typically easier to access. These states tend to have greater natural gas availability and less regulatory “red tape”.

Other factors tend to matter a lot less for where people build AI data centers.[^note-10] For example, some people might expect that data centers need to be located close to large cities, so that data can be quickly communicated to end users. But physical distance turns out to matter surprisingly little — models take orders of magnitude longer to process user requests than the time it takes for data to be sent across the globe. Even if a data center were placed on the Moon, model processing times might be longer than data communication times![^note-11]

There may be some use cases that need short data transfer times, such as autonomous vehicles or AI-driven video games. But in many cases, such as training and running language models, the speed of data transfer matters a lot less.

### Where power comes from ^where-power-comes-from

Of course, if AI data centers will collectively use 20 to 30 GW by late 2027 in the US alone, the power will have to come from somewhere. But where?

For their primary power, companies connect data centers to the grid and build new power plants to support them. Often, they’ll do both for the same data center.[^note-12] For example, Stargate Abilene [will initially rely on](https://cdn.prod.website-files.com/6855c1aa175582ee23e0aa19/68710273a71bb7c11049ba28_Crusoe_Impact_Report_2024.pdf#page=5) on-site natural gas power generation, then connect to the grid to scale up power supply.

When [power demand spikes](https://x.com/sama/status/1905296867145154688) or main sources are offline, data centers rely on backup power sources, typically diesel.[^note-13] This ensures that AI data centers consistently have enough power, optimizing their use of huge IT equipment investments.

Many power plants use natural gas turbines,[^note-14] like those supporting [OpenAI’s Stargate](https://cdn.prod.website-files.com/6855c1aa175582ee23e0aa19/68710273a71bb7c11049ba28_Crusoe_Impact_Report_2024.pdf#page=19) and [Meta’s Hyperion](https://www.datacenterdynamics.com/en/news/meta-announces-4-million-sq-ft-louisiana-data-center-campus/) data centers. [Natural gas is especially popular](https://www.eia.gov/analysis/studies/powerplants/capitalcost/pdf/capital_cost_AEO2025.pdf#) because it’s relatively cheap, it can be supplied all-day, and its power plants can be constructed fairly quickly.[^note-15] This is partially because regulations make dirtier energy sources (such as coal) harder to use at scale.[^note-16]

In the long run, companies plan to shift some of these data centers to more renewable energy sources and storage. For instance, Stargate will likely be [increasingly interconnected](https://www.mortenson.com/projects/abilene-data-center-development) with the grid, relying more on [Texas’s abundant wind power](https://ftp.puc.texas.gov/public/puct-info/industry/maps/elecmaps/gentable.pdf). Another example is the [Goodnight data center](https://www.co.armstrong.tx.us/upload/page/5361/docs/Public%20Notice%20for%20Tuesday%20October%2014%20%202025.pdf?utm_source=chatgpt.com), which is to be located near a [wind farm](https://www.thewindpower.net/windfarm_en_12365_goodnight-wind-farm.php) in Claude, Texas (no relation to Anthropic’s Claude).

Of course, these plans may be abandoned,[^note-17] and it’s not always obvious what the plans entail.  
For example, Microsoft intends to build a [250 megawatt solar project](https://blogs.microsoft.com/on-the-issues/2025/09/18/made-in-wisconsin-the-worlds-most-powerful-ai-datacenter/) as part of its plans for its Mount Pleasant data center. But the solar power isn’t for the data center itself – it’s to match the power from its primary natural gas with additional power that’s “carbon-free”.

## What’s so special about AI data centers? ^whats-so-special-about

### AI data centers have exceptionally high power densities ^ai-data-centers-have

All this power is used to run IT equipment, which is by far the biggest source of energy and the biggest expense in the whole data center. But it’s not just the total power that matters — what makes AI data centers exceptional is they use a lot of power in a small volume. That is, they have very high _power densities_.

The reason for the exceptional power density comes from the structure of AI data centers. To help computer chips like GPUs and CPUs rapidly communicate data with each other, they’re packed close together in vertical cabinet-like “server racks”. Dozens of GPUs can be packed into a rack — for instance, NVIDIA’s industry-standard [NVL72 GB200](https://www.nvidia.com/en-us/data-center/gb200-nvl72/) holds 72 GPUs.[^note-18]

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/cottier-topic-overview-ai-data-centers-img2-3703a5a8.jpg)

An NVIDIA NVL72 server rack holds 72 Blackwell GPUs, which are arranged close together in rows on the rack. Source: [Travis P Ball/Sipa USA via Reuters Connect](https://www.reutersconnect.com/item/nv-ces-2025-day-3/dGFnOnJldXRlcnMuY29tLDIwMjU6bmV3c21sX01UMVNJUEEwMDBPMUxFNFc)

But packing IT equipment close together comes at a cost. As the above image shows, each rack isn’t very big — it’s a little over 2 meters tall, and its cross section is around 0.5 square meters. Within that small volume, the processors use over 100 kilowatt (kW) of power — enough to power 100 American homes!

This leads to the enormous power densities that really makes AI data centers exceptional. Data centers that aren’t used for AI commonly use [10 kW per rack](https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2024.GlobalDataCenterSurvey.Report.pdf?version=0), around ten times less than the NVL72 rack.

### Huge power densities call for unique cooling systems ^huge-power-densities-call

With this huge power density, IT equipment starts to overheat, hurting performance. So data centers are designed to keep the equipment cool — but how?

Modern AI data centers use [liquid cooling](https://newsletter.semianalysis.com/p/datacenter-anatomy-part-2-cooling-systems) — allowing a liquid coolant to flow through metal plates mounted onto IT equipment, transferring heat to the coolant. The coolant then exits the server rack and transfers the heat to water, which flows out of the IT rooms before expelling the heat to the outdoors using specialized cooling equipment.

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/cottier-topic-overview-ai-data-centers-img3-a0e5f795.png)

Example of a plate that’s mounted onto a GPU to help with liquid cooling. Coolant flows in through one outlet and out the other, before transferring heat to water in the main cooling infrastructure of the data center. Source: [jetcool](https://jetcool.com/h100/)

There are two common ways to expel heat from the water.[^note-19] The first is to use a water-cooled chiller with an evaporative cooling tower. The chiller acts like a refrigerator, moving heat from the water inside to _another_ loop of water that flows outside, into a cooling tower. The cooling tower then exposes the hot water to outside air. Finally, the water evaporates to produce a cooling effect, in the same way that our sweat evaporates to cool our bodies down.

The second approach is to use an air-cooled chiller. Like water-cooled chillers, air-cooled chillers use refrigeration to move heat from the data center water to the outside air. However, air-cooled chillers suck air directly over the refrigerator coils to cool them down, rather than using an outer loop of water. Much more water can be reused with this approach, since water isn’t evaporated away.

Data centers with much lower power densities don’t need this sophisticated set-up. Instead, they typically rely on large fans and air conditioners to manage heat. But since air isn’t ideal for efficiently “soaking up” heat, these methods won’t cut it in AI data centers.[^note-20] Liquid coolants and water are far superior at removing heat in these conditions, which is why people often say that AI data centers use a lot of water.

## What does this all mean for AI progress and policy? ^what-does-this-all

### AI’s broad climate impact isn’t very big (yet) ^ais-broad-climate-impact

Since AI data centers use a lot of power and water, are they having a big negative environmental impact?

Realistically, AI hasn’t yet used enough power and water to have broad climate effects. While AI data centers collectively use [1% of total US power](https://epoch.ai/publications/power-demands-of-frontier-ai-training#:~:text=power%20generation%20capacity.-,Figure%202%3A,-Projections%20of%20growth),[^note-21] this is still substantially less than air conditioning (12%) and lighting (8%).

The story is similar for water. While US data centers [directly used](https://www.epri.com/research/sectors/technology/results/3002033251) around 17.4 billion gallons of water in 2023, agriculture used closer to 36.5 _trillion_ gallons — around 2,000× higher.[^note-22]

Nevertheless, AI data centers could have significant local effects in regions with less energy availability. And in time, AI data centers might start contributing to climate change in a significant way, if they continue to rely on fossil fuels. After all, we project AI data centers could demand [5% of total US electricity generation in 2027](https://epoch.ai/publications/power-demands-of-frontier-ai-training), and the data center buildout could continue from there.

Overall, we think it’s very unlikely that AI has had broad effects on the climate _thus far_ — but if trends continue, this could change within the next decade.

### Companies probably won’t need to decentralize AI training over the next two years ^companies-probably-wont-need

Data centers are growing fast enough that we don’t _need_ decentralized training — at least for the next two years.

On current [trends](https://epoch.ai/trends), the largest AI training run in two years will need around 2.5 million H100 equivalent GPUs.[^note-23] At the same time, we estimate that OpenAI/Microsoft’s Fairwater data center will have [double this compute capacity](https://epoch.ai/data/ai-data-centers). So there’s enough compute to keep scaling training in a single data center.

But it’s not clear that companies will do this in practice. On the one hand, single data center training might reduce construction costs.[^note-24] It might also make training simpler — for example, networking across multiple data centers introduces more points of failure that can reduce training run reliability. On the other hand, [decentralized training](https://epoch.ai/publications/could-decentralized-training-solve-ais-power-problem) across different locations makes it easier to [soak up excess power](https://www.dwarkesh.com/p/thoughts-on-the-ai-buildout) capacity.

Our best guess is that centralized training will continue being the norm for the next two years, given that data centers are growing fast enough to enable this. But it’s far from clear that this will be the case.

### Gigawatt-scale AI data centers are hard to secure ^gigawatt-scale-ai-data-centers

Relatedly, there’s been much discussion of AI data center security. Some fear that sensitive information about data centers could be leaked, and it’s challenging to prevent this entirely. As we saw earlier, gigawatt-scale data centers often involve thousands of people in construction from multiple organizations. Vetting everyone is hard!

It’s also hard to hide the location of data centers because their extensive cooling systems are large and hard to miss — they can even be identified using satellite imagery.[^note-25] If you see a building with a bunch of giant chillers next to it, there’s a good chance it’s a data center.

For example, if we look at satellite images of Stargate, we can very clearly see the cooling equipment surrounding data center buildings as they are brought into operation:

![](https://raw.githubusercontent.com/Lens-Academy/lens-edu-staging/staging/attachments/cottier-topic-overview-ai-data-centers-img4-af19bb83.png)

Zooming in on OpenAI’s Stargate Abilene data center, we see rows of cooling equipment (in black) surrounding data center buildings (in white/orange). Source: from Airbus, delivered by Apollo Mapping.

And this means the common analogy between AI development and the “[Manhattan Project](https://epoch.ai/gradient-updates/how-big-could-an-ai-manhattan-project-get)” is somewhat inapt — it’s substantially harder to keep a project of this kind of scale secret from the rest of the world.

## Conclusion ^conclusion

Data centers will be key to AI progress over the next few years, so it’s crucial that we understand them well. The core dynamic is scale, and the most important metric to pay attention to is power. Power plays a major role in determining where data centers are built, which countries can keep up with frontier AI development, and makes it hard to hide data centers from the rest of the world.

But of course, there are still many open questions. For example, after data centers are constructed, we often don’t know for sure who’s using the compute inside of them. And we also don’t know what actions different countries will take — for example, how will countries without much power capacity orient to massive AI data center buildouts?

For these questions, we’ll have to wait and see.

<hide>

_We’d like to thank Josh You, Jaime Sevilla, David Owen, Clara Collier, David Atanasov, Isabel Juniewicz, and Cody Fenwick for their feedback on this post._

</hide>

[^note-1]: Seattle uses around [9 million MWh of energy each year](https://seattle.gov/documents/departments/citylight/communications/2022financialstatement.pdf) (see pg. 96 of the linked report), which corresponds to (9 × 10^12) / 365 / 24 = 1 GW of power on average.
[^note-2]: GPT-4 was likely trained on a cluster of 25,000 A100 GPUs, each of which does around 3 × 10^14 FLOP/s, or around 7.5 × 10^18 FLOP/s in aggregate. In contrast, Stargate Abilene’s cluster is estimated to have 2 × 10^21 FLOP/s in compute capacity, which is over 250× higher.
[^note-3]: Each soccer field is [0.00714 square kilometers](https://en.wikipedia.org/wiki/Football_pitch). OpenAI’s Stargate facility in Abilene is built on a [875-acre](https://www.costar.com/article/573467529/nations-first-stargate-data-center-in-west-texas-is-already-in-expansion-mode) site, or 3.5 square kilometers.
[^note-4]: In July 2025, OpenAI’s Stargate data center had around [3,000 workers](https://www.enr.com/articles/61133-project-team-pushes-limits-on-abilene-data-center-job) on-site.
[^note-5]: Crusoe plans to grow their Abilene data center campus [to 1.2 GW](https://www.crusoe.ai/resources/newsroom/crusoe-expands-ai-data-center-campus-in-abilene-to-1-2-gigawatts) two years after the beginning of construction. It’s plausible that this could be substantially accelerated — xAI’s Colossus 1 cluster was reportedly constructed in [122 days](https://x.ai/colossus), though they were told that it would take two years to complete.
[^note-6]: We’ll likely see the world’s first gigawatt-scale AI data center early next year. The main candidates for this are Anthropic-Amazon’s Project Rainier, xAI’s Colossus 2, Microsoft’s Fayetteville, Meta’s Prometheus, and OpenAI’s Stargate.
[^note-7]: Apple’s 2024 iPad Pro has a “neural engine” specialized for AI, which performs around [38 trillion operations per second](https://www.apple.com/newsroom/2024/05/apple-unveils-stunning-new-ipad-pro-with-m4-chip-and-apple-pencil-pro/). In contrast, xAI’s Grok 4 model was trained on around [500 trillion trillion operations](https://epoch.ai/data/ai-models). So in total you’d need around 400,000 years of training! In practice this likely wouldn’t even be possible because of memory constraints, but this calculation illustrates just how compute-intensive it can be to train frontier AI models.
[^note-8]: These estimates are based on the [reported electricity generation](https://ourworldindata.org/grapher/electricity-generation?tab=table) in each of these countries in 2024.
[^note-9]: The largest planned data center we know of is [Microsoft Fairwater](https://epoch.ai/data/ai-data-centers), which we estimate will need 3.3 GW of power. This is about a tenth of the aggregate 30 GW estimate, so it would demand about 0.5% of power in the US, 0.25% in China, 2.5% in Japan, 5% in France, and 9% in the UK. This is more manageable at an aggregate level, but it would still be challenging to supply this power to a small region.
[^note-10]: Other factors include the slope of the terrain, whether the land is federally-owned, and the demand for “sovereign AI compute”.
[^note-11]: To see why, suppose you’re running a language model in Texas, and we want to see how long it takes to reach users in New York and Tokyo. If signals can be transferred at two-thirds of the speed of light (i.e. 200,000 km/s), and the distance between Texas and New York is around 2,500 km, then it takes around 2,500 km / (200,000 km/s) = 12.5 milliseconds for responses to reach users. The distance between Texas and Tokyo is around 10,000 km, so the travel time is around four times longer. In contrast, current frontier models generate around [100 words per second](https://artificialanalysis.ai/), so it’d take on the order of 10 seconds to generate a typical response of around 1,000 words, almost a thousand times longer than 12.5 milliseconds. Even if we placed a data center on the moon, the latency would still only be around 2 seconds.
[^note-12]: Yet another approach could be used when AI developers are desperate for power. It is called “[data center flexibility](https://www.datacenterflexibility.com/)”, which involves significantly reducing a data center’s load around 1% to 5% of the time during peak power demand, in exchange for access to power that wouldn’t otherwise have been available. Power suppliers benefit from this arrangement, because it reduces the risk of blackouts and reduces strain on the local grid.
[^note-13]: For example, plans for one of Anthropic’s Project Rainier data centers include 238 “[diesel-fired critical emergency generators](https://ecm.idem.in.gov/cs/idcplg?IdcService=GET_FILE&dID=83831914&dDocName=83835957&Rendition=web&allowInterrupt=1&noSaveAs=1)”.
[^note-14]: Natural gas turbines burn natural gas in compressed air to turn a turbine, which helps generate electricity.
[^note-15]: The US Energy Information Association [reports](https://www.eia.gov/analysis/studies/powerplants/capitalcost/pdf/capital_cost_AEO2025.pdf) around 20 examples of power plants with different energy sources, and the cheapest plants per kilowatt use natural gas (the full set of numbers can be found in this [spreadsheet](https://docs.google.com/spreadsheets/d/19ffmm8PwixHjPlXbbOuWNCxgp80aTGhzk8SAxmhPo14/edit?usp=sharing)).
[^note-16]: For example, although diesel is a common source of backup energy, it generally hasn’t been used very much at AI data centers. This is likely due to [Title V of the Clean Air Act](https://www.aqmd.gov/home/permits/title-v/what-is-title-v-), which subjects facilities emitting more than 100 tons of pollutants per year to major permitting requirements. In a data center with gigawatt-scale generators, these limits may be reached in just a few hours of operation, effectively restricting diesel to short-term backup roles. That said, it is sometimes possible to circumvent these kinds of permitting bottlenecks. For instance, xAI may have deployed a bunch of natural gas turbines [prior to receiving permits](https://www.datacenterdynamics.com/en/news/elon-musk-xai-gas-turbines-memphis/).
[^note-17]: There’s already some precedent for plans changing — for example, Crusoe’s Goodnight data center recently [scaled back its construction plans](https://www.newschannel10.com/2025/10/18/armstrong-county-ai-data-center-project-scaled-back-original-plan/) from seven buildings to as few as three or four.
[^note-18]: Note that this contains 36 “Grace Blackwell Superchips”, each of which consists of two Blackwell GPUs and one Grace CPU.
[^note-19]: A third approach is to “[pour the hot water into the river](https://www.eia.gov/todayinenergy/detail.php?id=3950)”, but this can harm local aquatic wildlife and is regulated under the Clean Water Act in the US.
[^note-20]: As an analogy, you can cool a hot saucepan much faster by pouring cold water onto it compared to blowing cold air onto it!
[^note-21]: Currently, AI data centers collectively use around 5 GW of power in the US, compared to around 500 GW in total power capacity in the country.
[^note-22]: Agriculture used [100 billion gallons of water _a day_](https://pubs.usgs.gov/publication/pp1894D/full?utm_source=chatgpt.com) in 2023, or 36.5 trillion gallons of water over the year.
[^note-23]: Grok 4 was trained on about [100,000 H100 equivalent GPUs](https://docs.google.com/document/d/1gF9VLRaQx__TN2pdgs-P4K_UEW5PhMQ2tGwJPwPcV6A/edit?tab=t.0), and training compute grows at [5× per year](https://epoch.ai/trends) in frontier models. So within two years we’ll need a cluster of around 2.5 million GPUs. In practice the number could be lower than this, since [training runs could get longer](https://epoch.ai/data-insights/longest-training-run) over time.
[^note-24]: It might be cheaper to build (say) a single 5 GW data center than five 1 GW ones in different locations. For example, if you build in a single location, you only need to get regulatory approval for that one place, whereas you need to do so multiple times for multiple locations.
[^note-25]: It’s important to expose cooling systems to the atmosphere, such as to release water vapor or expel hot air. Since the power density is so high, cooling equipment has to go outside, rather than just blowing air out of the sides of the building.
