---
id: 8ef4ef35-c3e1-4774-8caa-b048a9ce7f9d
priority: medium
courses:
  - "[[../courses/in-development/Context Accelerator]]"
---
Understand why the chips that frontier AI runs on pass through so few hands, and why that gives governments a grip on AI. A leading AI chip is typically designed by Nvidia or one of a handful of others, and made by TSMC, mostly in Taiwan, using machines, some of which only ASML can build. Know what keeps each step so hard to enter, and what has to stay true for the chain to work as a lever.

Export controls, chip tracking and plans for checking an international agreement all rely on a few points in this chain that governments can reach. If you know where those points are, and how hard they would be to route around, you can judge how much such measures can achieve, and for how long.

**What you'll be able to do:**
- Given one of the **stages of the supply chain**, name the firm or firms that lead it (as of late 2026) and say in a sentence what that stage contributes to a finished AI chip.
- Given one of the **reasons for concentration**, say in a sentence or two how it keeps a stage in few hands, and name a stage where it matters most.
- When asked, say in two or three sentences why it matters that the supply chain is held by a few firms, most of them based in the US or allied countries: why that lets governments influence who can build frontier AI, and what has to stay true for that to keep working.
- Given a measure that works through chips, such as a ban on selling chipmaking machines to a country or a requirement that exported chips report their location, say which **stage of the supply chain** it relies on and which governments or firms have to go along with it.
- When asked, say in a sentence or two why Taiwan matters to the supply chain, and what a disruption there, such as a blockade, would mean for the supply of AI chips.
- Given a development, such as a new chip factory outside Taiwan, a Chinese firm making advanced chips without the newest machines, or an AI developer switching to chips it designs itself, say which **stage of the supply chain** it affects and whether it makes that stage more or less concentrated, or easier or harder for governments to reach.

**Stages of the supply chain:**
- designing the chips: Nvidia above all, alongside AMD and chips that large AI developers design for their own use, such as Google's TPUs
- making the chips and packaging them with their memory: TSMC, which makes almost all leading AI chips, whoever designs them
- high-bandwidth memory, the stacked memory chips packaged beside the processor: SK Hynix, Samsung and Micron
- the machines that make chips: ASML, the only maker of the extreme ultraviolet (EUV) lithography machines needed for the most advanced chips, and a few US and Japanese firms for most other tools

**Reasons for concentration:**
- cost and scale: a leading-edge chip factory costs tens of billions of dollars, so only firms with the largest sales can pay for each new generation
- know-how: skills built up over decades, much of it learned on the factory floor, which can't be bought or copied quickly
- software lock-in: most AI code is written for Nvidia's CUDA software, so moving to another company's chips takes time and effort

%% Not covered here: governing AI through compute in general, including chip tracking ([[Compute governance]]); controls on chips and chipmaking machines for China, and whether China can make its own ([[Export controls]]); verifying a treaty through chips ([[International AI treaty]]); the data-center buildout ([[Data centers and energy]]); the US–China state of play ([[US–China AI competition]]). %%

%% Why this node, and why these parts: Compute governance lists "a concentrated supply chain" as one of compute's four properties but doesn't explain it; Export controls, chip tracking and treaty verification all assume it. People working on AI governance hear "Nvidia, TSMC, ASML" constantly and need to know what each does and why it can't easily be replaced, because that is what decides how long a chip-based measure can hold. The stages list is the chain at the level of firms a reader will meet in the news; we added high-bandwidth memory and packaging, which the scope note doesn't name, because a well-informed reader would expect them (memory is under export controls, and packaging and memory have been the bottlenecks on AI chip supply), and put the non-lithography toolmakers into the machines item because they are why US rules reach chipmaking at all. The reasons list gives three distinct mechanisms (money, know-how, customer lock-in) so learners can say which stages are hardest to route around; lock-in mainly protects Nvidia, which is why custom chips matter. The lever ability ties it back to governance without reteaching Compute governance's uses and weaknesses; the measure ability is where the chain meets policy (which chokepoint, whose cooperation). Taiwan is one ability, as the scope note asks: why it matters and what disruption would mean, not cross-strait politics. The developments ability is the Level 3 payoff: reading news (Arizona fabs, Chinese chips, custom chips) for what it does to the chokepoints. We left out executives (scope note), chip design software and raw materials (real chokepoints, below the inclusion bar), process-node detail, market shares as figures (they date fast; questions should test who leads, not percentages), and whether China can build its own chips, which Export controls covers as an argument. %%

## Self-check
How well do you know where AI chips come from, and why that gives governments a handle on AI?
- I could walk through each step of the chain, say why each is hard to replace, and judge whether a rival could get around it. → mastered
- I know the main firms involved, but couldn't say why so few can do each step or what that means for governance. → check
- I know most AI chips come from a few companies, but not much more. → prime
- It's new to me. → learn

## Requires

## Helpful first
- [[Compute]]
- [[Compute governance]]

## Lenses
A few firms make the chips that frontier AI runs on. Yashvardhan Sharma's guide, updated in September 2026, takes the chain stage by stage. The lens starts with the opening of the lithography chapter, shown without its title, then gives "Foundries and Fabs" up to "Key evaluation criteria" and the openings of "Memory and HBM" and "Advanced Packaging". Each opening runs to just after its chokepoint card. At each stage, pay attention to what stops a rival catching up.

- [[../Lenses/Sharma - Lithography, foundries, memory and packaging|How AI Chips Are Made (Chip Supply Chain)]]

The guide's "Geopolitics" chapter turns to what governments do with the chain. The lens shows the chapter's opening, up to its account of the US export-control campaign. Read it for why it matters which countries hold each stage.

- [[../Lenses/Sharma - Geopolitics, chokepoints and who holds them|Geopolitics, from How AI Chips Are Made (Chip Supply Chain)]]

The guide says little about why AI developers stick with Nvidia. If the reasons are new to you, read "Software Ecosystem Gaps" in this July 2025 Epoch AI piece. Its section "Manufacturing Limitations and Export Controls" covers making chips without the newest machines.

- Optional: [[../Lenses/blablov-why-china-isnt-about-to-leap-ahead-of-the-west-on-compute|Why China Isn't About to Leap Ahead of the West on Compute (Epoch AI)]]

If you want to know to what extent TSMC's Arizona factory has reduced the reliance on Taiwan, read this December 2026 report.

- Optional: [[../Lenses/New York Times - TSMC's Arizona factory and the reliance on Taiwan|Taiwan Chip Giant's US Factory in the Spotlight Amid Global AI Contest (The New York Times)]]

The cards add two chapters of the guide that the path skips.

- Going further: [[../Lenses/Sharma - Chip design, EDA and IP|Chip Design, from How AI Chips Are Made (Chip Supply Chain)]]: the design stage, including the design software that only three firms sell and the custom chips that large AI developers now design, mostly with Broadcom. The lens shows "Chip Design, EDA and IP" up to "Key evaluation criteria".
- Going further: [[../Lenses/Sharma - The economics of AI chips|Economics, from How AI Chips Are Made (Chip Supply Chain)]]: what each part of one Nvidia chip costs to make, and which firms along the chain earn the most. The lens shows "The Economics of AI Chips" up to "Key evaluation criteria".

## Tests
#### Question: Open
id:: 9d02f34a-6aa3-4646-a0e9-06c9fd85c7b8
level:: basic
content:: Which firms lead the design and the manufacture of leading AI chips? And why does having so few firms at these steps give governments a lever over who can build frontier AI?
example-answer:: Nvidia leads the design of AI chips; TSMC, mostly in Taiwan, makes almost all leading AI chips, whoever designs them; and ASML is the only maker of the extreme ultraviolet (EUV) machines needed for the most advanced chips. Because each step is held by one or a few firms, mostly in the US or allied countries, those governments can set rules on what the firms sell and to whom, and a buyer who is refused can't easily get the chips elsewhere.
assessment-instructions:: Target mental model: Nvidia leads AI chip design (alongside AMD and chips that large AI developers such as Google design for themselves); TSMC manufactures almost all leading AI chips, whoever designs them, mostly in Taiwan; ASML is the only maker of the EUV lithography machines needed for the most advanced chips. Because each step is held by one or a few firms, mostly based in the US or allied countries, those governments can control what the firms sell and to whom (for example by export controls or by requiring chips to be tracked), and a refused buyer has no ready alternative, since the steps are hard to enter. Naming the designer and the manufacturer, and saying that governments can control the few firms, with no easy alternative for buyers, is enough; ASML and high-bandwidth memory need not be mentioned.

#### Question: Choice
id:: 670ce16c-f3c4-46ed-ad40-e6ea81b45807
content:: Which of these stages of the AI chip supply chain depends on a single company that has no commercial rival?
options::
- [x] Building the lithography machines that print a chip's finest layers
- Designing the processors that most AI training runs on
- Making the stacked high-bandwidth memory placed beside the processor
- Manufacturing leading-edge AI chips for the companies that design them
shuffle:: true

#### Question: Choice
id:: 377eba7e-27b3-4a7e-baa6-2ae13f035815
content:: A leading AI chip is packaged with stacks of high-bandwidth memory beside the processor. As of late 2026, which firms make nearly all of that memory?
options::
- [x] SK Hynix, Samsung and Micron
- TSMC, Samsung and Intel
- Nvidia, AMD and Broadcom
- Kioxia, Western Digital and Micron
shuffle:: true

#### Question: Open
id:: f3d7fec4-dcb6-449a-ab7b-322085836680
content:: Several large AI developers, such as Google, now run much of their AI work on chips they design themselves instead of Nvidia's. Why has moving away from Nvidia's chips been hard for most AI developers? And does a shift to custom chips make it harder for governments to use the chip supply chain to control who gets advanced AI chips? Explain. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: Why switching is hard: most AI software, tools and engineers' experience are built around Nvidia's CUDA software, so moving to another company's chips means rewriting or adapting code and tools, which takes time and effort (software lock-in). Accept the same point without the name CUDA ("the software ecosystem is built for Nvidia"). Give 25 if the answer says only that Nvidia's chips are faster or better, with nothing on software or the cost of switching.
- 50: Mostly not: custom chips weaken Nvidia's hold on design, but they are still made by TSMC, with machines from ASML and a few other firms, and use high-bandwidth memory from the same three makers, so the manufacturing, memory and machine chokepoints that governments rely on stay in place (and the big custom-chip designers are themselves US firms). Accept "a little: design becomes less concentrated" if the answer also says the later stages still apply. Doesn't count if the answer says custom chips let developers escape the chokepoints or the controls.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Most AI code is written for Nvidia's CUDA software, so switching means costly rewriting. Custom chips weaken Nvidia's grip on design, but TSMC still makes them on ASML's machines, so the main chokepoints governments use are untouched."

#### Question: Open
id:: 73524495-fc1a-4f6b-88de-5f3e9895533d
content:: Suppose a US law required every advanced AI chip that a US company sells abroad to report its location. Which stage of the supply chain would the law work through, and which firms would have to go along with it? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: The design stage: the firms that design and sell the chips (Nvidia, AMD and the US developers or partners designing custom chips) would have to build the reporting feature into their chips or the software that runs them, and they are within US reach. Accept "the chip companies such as Nvidia" without the word "design". Doesn't count if the answer says the law works mainly through TSMC or ASML, since a manufacturer or toolmaker makes the chip to the designer's plan and isn't the one exporting it from the US.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It works through the design stage: Nvidia, AMD and other US chip designers would have to build the reporting into their chips."

#### Question: Open
id:: 052c1b7d-032a-4013-b652-b1ffa53b95b4
content:: Suppose a blockade cut Taiwan off from world trade for a year. What would that do to the supply of new leading AI chips, and why couldn't factories outside Taiwan make up the shortfall within that year? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: The supply of new leading AI chips would mostly stop, or fall to a small fraction, because TSMC makes almost all of them and does most of that manufacturing, and nearly all the packaging of AI chips with their memory, in Taiwan. Chips already installed in data centers would keep running. Doesn't count if the answer says only that prices would rise, without a sharp fall in supply.
- 50: Why other factories couldn't fill the gap, any one of: there is little leading-edge capacity outside Taiwan (TSMC's Arizona factory is a small share of its output, and its chips are still packaged in Taiwan; Samsung and Intel make few leading AI chips and are less proven); building and equipping a new leading-edge factory costs tens of billions of dollars and takes years; it takes years to train a workforce that can run the process with good yields; chip designs are made for TSMC's process, so moving them to another manufacturer takes a long redesign.

Recent facts (as of December 2026; recheck before use): TSMC's first Arizona factory makes 4 nm chips, including Nvidia Blackwell wafers since October 2025, and is roughly 10–12% of TSMC's supply (analyst estimate, The New York Times, 4 December 2026); packaging of these chips is still done in Taiwan. All six of TSMC's largest factories are in Taiwan.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Almost all leading AI chips are made and packaged by TSMC in Taiwan, so new supply would nearly stop. Other factories have little leading-edge capacity, and building and staffing new ones takes years, not months."

#### Question: Choice
id:: dc495b07-8f83-4159-896c-0962d4cf74cb
content:: In October 2025 TSMC, the firm that makes almost all leading AI chips, began making Blackwell chips, Nvidia's newest AI chips at the time, at its factory in Arizona. As of December 2026, how far had the Arizona factory reduced the supply chain's reliance on Taiwan?
options::
- [x] A little: it made about a tenth of TSMC's supply, and its chips were still packaged in Taiwan
- Largely: Nvidia's chips for US customers were by then made and packaged entirely in Arizona
- Not at all: it made only older, less dense chips that aren't used in AI accelerators
- By about half: TSMC had moved most of its new leading-edge capacity to the United States
shuffle:: true

#### Question: Open
id:: cbcd0e39-5ad4-4380-a5d7-e2acf506ce50
content:: A government in an allied country gives a chipmaker tens of billions of dollars to build a factory meant to match the best of TSMC, the firm that makes almost all leading AI chips, and the chipmaker can buy all the machines it needs. Once the factory is built and equipped, what would still stand in the way of making leading AI chips as well and as cheaply as TSMC, and why can't more money fix that quickly? Answer in a sentence or two.
assessment-instructions:: Score out of 100.
- 100: Any one of: know-how: running the process well, so that most chips on each wafer work (good yields), depends on skills and experience a workforce builds up over years, much of it learned on the factory floor, which money can't buy or copy quickly (a working line takes five to ten years); customers and scale: chip designers stay with TSMC because its process is proven and their designs are made for it, so a newcomer struggles to win the large volume of orders that pays for each new generation, and orders follow a proven record, which takes years to build. Give 50 if the answer says only that it takes time, or that there is a "learning curve", without saying what has to be learned or won. Doesn't count if the answer says the obstacle is getting the machines, since the question rules that out.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Getting good yields depends on years of experience running the process, much of it learned on the factory floor, and you can't buy a workforce that already has it."

#### Question: Open
id:: 67e32ef2-80da-4adc-b865-02e0668c83a6
content:: Why does each new generation of leading-edge chipmaking tend to leave fewer firms able to keep up? And name one stage of the AI chip supply chain other than manufacturing the chips where the same pressure keeps the number of firms small. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 60: Why, any one of: each new generation of factory (and its machines) costs more, now tens of billions of dollars, so only the firm or firms with the largest sales can pay for it; a firm that falls a generation behind loses customers and revenue, so it can afford even less of the next one, and the gap feeds on itself; each generation is harder to run well, and the leader's accumulated know-how (yields, experience) compounds, so laggards fall further behind. Doesn't count if the answer says only that the technology is "complicated", without saying why that leaves fewer firms.
- 40: Another stage where the same pressure applies, with a few words on how, any one of: chipmaking machines (developing EUV lithography took decades and billions, and only ASML succeeded); high-bandwidth memory (expensive memory factories and hard stacking, leaving three makers); chip design (design and mask costs rise with each generation, and the software around a leading AI chip takes years to build, so few firms beyond those with the largest sales, or developers with huge needs of their own, keep up).

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "Each new factory costs tens of billions, so only the firm with the biggest sales can pay for the next one, and anyone who falls behind loses customers and falls further behind. The same goes for lithography machines, where only ASML managed to fund EUV."

#### Question: Open
id:: f75ac99b-b2f3-48b3-9366-ff724671fd84
content:: Governments can use the AI chip supply chain to influence who can build frontier AI, because a few firms, most of them based in the US or allied countries, hold each stage. Name two different things that would have to stay true for this lever to keep working over the next ten years. Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: A first condition, from this list.
- 50: A second, different condition, from this list.

Conditions: the stages stay concentrated, with no rival supply chain able to make leading chips at scale (for example, China can't build its own EUV machines, high-bandwidth memory or leading-edge factories); the countries where the key firms sit (the US, the Netherlands, Japan, South Korea, Taiwan) keep cooperating, so a buyer refused by one can't get the same thing from another; Taiwan's factories stay working and reachable, not cut off or captured; frontier AI keeps needing large numbers of leading chips, so that controlling them still matters (better algorithms or older chips don't make up the difference); chips can't easily be smuggled, diverted or rented around the rules, so that control of the firms translates into control of who uses the chips; the firms comply with the rules rather than working around them.

If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "No one, especially China, must be able to build a rival chain, such as its own EUV machines. And the US's allies, like the Netherlands and Japan, have to keep enforcing the same rules."

#### Question: Open
id:: 7d8dfe18-5ce8-4942-96ef-e5f2cf0bedd2
content:: Chinese chipmakers have made 7 nm-class AI chips without extreme ultraviolet (EUV) machines, using older deep ultraviolet (DUV) machines to print each of the finest layers in several passes. What does this show about the chipmaking-machine chokepoint, and what does it not show? Answer in two or three sentences.
assessment-instructions:: Score out of 100.
- 50: What it shows: denying EUV machines alone doesn't stop a country from making chips a few generations behind the leading edge; older machines it already has, used in more passes, can reach 7 nm-class chips, so the EUV chokepoint is less absolute than "no EUV, no advanced chips" suggests.
- 50: What it doesn't show, any one of: that China can make such chips in large volumes, cheaply or with good yields (more passes mean more steps, more defects and less output; SMIC's 7 nm capacity is small); that it can reach the leading edge, where EUV is still needed in practice; that it no longer depends on foreign machines, since the DUV machines and many other tools come from ASML and US and Japanese firms, are themselves controlled, and need parts and servicing. Doesn't count if the answer says the machine chokepoint has been broken or no longer matters.

Recent facts (as of September 2026; recheck before use): SMIC makes Huawei's AI chips; its 7 nm capacity is small enough that Huawei has to choose between its phone chips and its AI chips (Sharma, How AI Chips Are Made, citing CSET). Epoch AI estimates Huawei's 2026 output at under 4% of Nvidia's computing power.
If the answer is correct by a route these elements don't list, give it full marks.
A passing answer could be: "It shows that without EUV a country can still make chips a few generations behind, using older machines in more passes. It doesn't show it can make them in volume or at the leading edge, and it still relies on foreign DUV machines and tools."
