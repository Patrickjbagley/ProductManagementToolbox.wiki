# Goal of a story
A user story is a commitment to resolve a singular goal, and is used as a compass to ensure PM, PD, and PE Alignment on the important aspects of that goal. We write stories only when we need them; in Lean, we want to keep our ticketing systems free of potential work so we stay focused on ONLY the most important things we have committed to tackling. 

Stories are the beginning of conversations; they're not meant to be 100% detailed or complete, and should leave room for engineers to make decisions in the code.  

# Templates
## User Story

### User Story
**As a** [user type]  
**I want to** [outcome]  
**So that** [measurable impact]  
 
> Optional: make this a problem statement instead by adding  
> **But** [current pain point]  
> **Which results in** [Measuable negative impact]   

### Notes
- [TBD]

### Acceptance Criteria 
[Scenario 1]    
GIVEN [Environment variables are true]    
WHEN [User takes specific action]    
THEN [User sees specific outcome]  
  
[Scenario 2]    
GIVEN [Environment variables are true]    
WHEN [User takes specific action]    
THEN [User sees specific outcome]   
 
## Bugs

### Problem Statment
**As a** [user type]  
**I want to** [outcome]  
**So that** [measurable impact]  
**But** [current pain point]  
**Which results in** [Measuable negative impact]   

### Notes
- [TBD]

### Steps to recreate  
1. Step one (usually includes a URL to navigate to)
2. Step two
3. Step three  
  a. EXPECTATION: [expectation]  
  b. REALITY: [result of the bug]

# Why we use this format:
We kick off a story with a **User Story** to keep everyone focused on the outcome that the user needs to succeed. It does not focus on outputs; a user doesn't need a feature, they typically need to do something easier/faster/clearer. 

By the time we're writing a story, the solution should have had team buy-in, typically resulting in a mock by design. The mock and additional implementation details can be placed in the **Notes** for reference.

**Acceptance Criteria** are instructions to yourself in the future to prove the application is in a state that meets the user's goals. ACs are written in Gherkin syntax and should be written from the user's perspective; this results in very clear, outcome-based requirements that we've confirmed solve the user's need. While the typical syntax is "GIVEN, WHEN, THEN", you can use "AND" or drop the "WHEN" if the output doesn't require user action. As an example:  

* GIVEN I am looking at the live pageviews dashboard at (URL)    
* WHEN someone new visits a page (example URL) 
* THEN I see the pageviews go up by one on the pageviews dashboard. 

> **Patrick note**: including URLs not only speeds up your testing process, it also enables others to test for you if you're out of office, keeping your team moving!