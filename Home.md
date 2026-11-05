# Overview
Below you'll find a few thoughts, resources, and tools I've collected/compiled during my time at USCIS to improve our product strategy and product practices. I've geared most of my writing below toward Product Managers, but anyone is welcome to use any of these tools!

## Product Mindset & Parting Thoughts

### Why Have a Product Mindset?
When the landscape around you is changing rapidly, you need a quick way to respond. We see tech advances, policy and legal changes, and actual human migration patterns changing the needs of our organization on a regular basis. What we envision as a "solution" may not work in the landscape we find ourselves in a few weeks, months, or years from now. To mitigate this risk, we focus on a solution-free vision and deliver value quickly through small iterations toward this vision. The solutions we build should be problem-focused and generalizable so we can solve that problem for as many people as possible, and shifting the details as the landscape shifts is easy because they're generalized. Finally, we regularly re-evaluate how well our solutions are working and make changes as needed.

Simply put, a product mindset enables rapid flexibility in the structures you're building, enabling just-in-time responses to ever-changing circumstances.

### Product Mindset
* **Set a vision.** Know what problem you want to have solved 5 years from now. If you don't know where you're headed, how can you tell if you're going in the right direction?
* **Outcomes over outputs:** It doesn't matter if you launch a feature if you didn't solve the problem. Users don't want a button or a specific feature or app; they want things to be easier/faster/more easily understood.
* **Measure. Measure. Measure.** Good teams use data to MAKE decisions. Set a metric-driven goal post, build toward it, and measure along the way. Use BOTH adoption and value metrics, not just one.
  * Find an adoption metric to show you're gaining new users and/or your users are using the full spectrum of your features.
  * Find a value metric that shows WHY users would adopt your solution. Time saved is usually a good starting point.
  * Most of the time, percentages are better than raw counts. Let's say you want to reduce service tickets, and last month you got 10 snow tickets out of the 100 worked cases. This month, you got 15 service tickets over 200 cases; your count went up, but your percentage of cases impacted went down, from 10% to 7.5%. Have both the number and the integer handy, though - knowing that we made a specific task 75% faster is great, but hearing that we're saving 1,500 hours a month is what people hear before they buy in.
* **"Lean" product management** is an ideal, and not a rigid practice. When the feedback is "That's not lean," there is no framework (e.g., Scrum, SAFe Agile) to compare the work against. Being "lean" means leveraging the scientific method—hypothesizing and testing a hypothesis—in quickly deliverable work that proves whether your hypothesis is true or not; this is called an MVP. Not being lean means not validating these hypotheses or delivering value as quickly as possible.
* Melissa Perri's **"Product Kata"** is the closest you'll come to a framework. Patrick's paraphrasing of the steps is:
  * Identify your vision
    * Where do you want to be in 5 years? If you're struggling with your vision, check the visioning exercise in the PM toolbox section below.
  * Measure your current state
    * Know where you're at. If your goal is to walk to San Francisco, California, how you get there will change drastically depending on where you start— Portland, Oregon, or Miami, Florida.
    * Get measurements. Use them afterward to prove if you moved the needle.
  * Set a goal
    * Where can we reasonably get to next?
    * Challenge your riskiest assumptions first—if you're wrong about those, anything you build leading up to the final build will be for nothing.
  * Build an MVP and Measure
    * Look at the MVP list in the PM toolbox—not every MVP is building software! If your riskiest assumption is "Users want me to solve this problem," a fast cycle sketch test might be all that's needed to prove if you're right!
    * Measure, measure, measure.
  * Repeat
* **Use a product mindset for EVERYTHING**—staffing issues, restructuring, team norming, improving meeting effectiveness, etc. If you can name it, it benefits from having assumptions challenged, setting a goal, running experiments, and being open-minded on the way to achieving your goal.
  * This PDF (TBD) is a presentation I gave on this philosophy—you might miss some details because I'm not walking you through it, but there's still a lot of easily understood material!

### Parting Thoughts
In IT, the vision we should hold for ourselves is to "Leverage technology to allow all staff to meet demand by building solutions ONCE that work for everyone." 

## Teaming
These are the things I've seen work well to help a team be as successful as possible:
* **Make your own framework:** Scrum, Safe Agile, Sprints, etc., are boilerplate; using these frameworks and exercises as-is will not lead to success. Start with a framework if you think it will be helpful, but edit it to meet your needs, remove anything that doesn't explicitly add value, run an experiment to try the framework, and continue iterating until you find success.
* **Update your framework:** What worked for a team of 60 may not work for a team of 120. What worked when it took months to deliver value may not work when it only takes hours. Revisit your framework REGULARLY and modify it. It's not a failure to adapt to your environment; it's only a failure if you're holding yourself back from producing better work.
* **Balanced teams:** I don't know everything, and neither do you. No one is right all of the time. On previous teams, we relied on a balance of Product Managers, Design, Engineering, and business stakeholders, all collaborating to reach a solution. We're wrong a LOT less often when we do this.
* **Pairing:** Don't you hate it when there's only one person on a team who knows how something works, and they're unavailable? Me too. Pairing mitigates this and makes the whole team stronger. Two people, working together on a shared goal. It's nice.
* **User-centered design:** This one is obvious, but to be human is to err. Technologists who used to be the user type they're building for forget that the systems they worked in have changed. Designers who observe a user having a pain point in real life forget that not every user has the same pain points. Do interviews, do observations, get metrics, but validate when you've pushed out a solution that you were right and that you helped the users. If you don't, you're not user-centered, you're centered on your own ideas.
* **Outcomes are for leaders, too:** When you reach a leadership role, your job changes. You're no longer in charge of fixing something; you're in charge of making sure your team can fix something. Remember when your boss told you what to do, and you thought it was a bad idea? The people you lead will feel that too. Please give them the outcome and help them reach the best conclusion for themselves, and be open to solutions that look different from yours as long as they achieve the outcomes you set.


## PM Toolbox Templates 
This is a WIP as I migrate old PDFs into GitHub; if it's hyperlinked, it's been migrated! 
* [Outcome-oriented roadmap](https://github.com/Patrickjbagley/ProductManagementToolbox/wiki/Roadmap-Philosophy)
  * Prioritize OUTCOMES, then find a solution within your constraints. Set a metric to achieve for each outcome, and prioritization should be easy.
* [Prioritization exercises](https://github.com/Patrickjbagley/ProductManagementToolbox/wiki/Prioritization)
* [Lean experiment starter pack](https://github.com/Patrickjbagley/ProductManagementToolbox/wiki/Lean-Experiment-Start-Pack)
  * The essentials for selling your pitch to solve a problem.
* [User story template and guidance](https://github.com/Patrickjbagley/ProductManagementToolbox/wiki/Story-Writing)
  * I've used other story frameworks, and none have had close to the success in getting accurate deliverables back than this framework.
* Visioning exercise
* Alignment exercise
  * Not sure where to go next? Have many problems to fix and are having trouble prioritizing? Are people disagreeing on direction? Use this. It will take a few hours of collaboration, but you'll set yourself up for 6+ months of success.
* Team Norming
  * This is a collection of exercises for a team to get to know one another—you can do one, all, or none!
* [MVPs](https://github.com/Patrickjbagley/ProductManagementToolbox/wiki/MVPs)
  * What is an MVP? What kinds of MVPs have already been identified? What are the benefits and pitfalls of different types of MVPs? I got your answers right here.
  * This is actually taken from the book The Startup Way by Eric Ries; I can't take credit for this.

## Recommended Books
* [The Lean Startup by Eric Ries](https://bookshop.org/p/books/the-lean-startup-how-today-s-entrepreneurs-use-continuous-innovation-to-create-radically-successful-businesses-eric-ries/3cb6bdcf8f1bebc2?ean=9780307887894&next=t&utm_source=google&utm_medium=pmax&utm_campaign=16243454879&utm_content=&utm_term=%7Bsearchterm%7D&gad_source=1&gad_campaignid=16235479093&gbraid=0AAAAACfld40x5v-w7WyYVmnj1Icu_ug0x&gclid=CjwKCAjwjffHBhBuEiwAKMb8pI-PcaXWlydPyiT1hDuxO2rhT3_PohGtddaRT1_s5OvH_QmbqkvdAxoC_hQQAvD_BwE)
  * This is a must-read for having a proper product mindset in today's environment. My high-level pitch here is that "waterfall" was created in tech when the fastest we could deliver value was every few years in a physical device. The term "Agile" was coined when the quickest we could provide value was every 6-12 months via a CD-ROM. Today, we can deliver value in an hour by pushing code to production; don't limit yourself to frameworks designed for slower delivery.
* [Escaping the Build Trap by Melissa Perri](https://bookshop.org/p/books/escaping-the-build-trap-how-effective-product-management-creates-real-value-melissa-perri/577345c1c9e989bc?ean=9781491973790&next=t)
  * This is an excellent read for anyone looking to pursue a career in product management. Additionally, if you feel stuck in a cycle of building things without knowing whether you're actually successful, this is a helpful tool!
* [Recoding America by Jennifer Pahlka](https://bookshop.org/p/books/recoding-america-why-government-is-failing-in-the-digital-age-and-how-we-can-do-better-jennifer-pahlka/57160abbf569a63b?ean=9781250342737&next=t)
  * A MUST-READ for any government technologist. I can't tell you how many times the examples in this book match my own experiences.