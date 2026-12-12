---
layout: default
title: <Reggie Harris>
permalink: /mae4300portfoliosubmission/
---
## MAE 4300 Portfolio Submission
#### Introduction
On October 29, 2018, Lion Air Flight 610 crashed into the Java Sea. Less than five months later, on March 10, 2019, Ethiopian Airlines Flight 302 went down near Addis Ababa. Both planes were Boeing 737 MAX jets, and 346 people died in the two crashes. The aircraft were certified, and the crews had been trained to a standard Boeing and the FAA approved, yet in both cockpits the pilots were fighting a flight control system that wasn't in their manuals.
There were plenty of ethical failures in the MAX program. I think the biggest was the decision to leave that system out of pilot documentation, and I think it came from the same place as the rest: Boeing let schedule, competition, and budget take priority over safety. In this essay, I use the Luegenbiehl framework and the ASME Code of Ethics to trace that cause through the documentation decision, examine the constraints engineers were working under, and suggest how it could have been prevented.

#### Background
Boeing built the MAX to compete with a more fuel-efficient Airbus jet. Instead of starting from a clean sheet, it hung larger engines on the existing 737, and that changed how the plane handled at high angles of attack. To make the MAX fly like the older model, Boeing added software called MCAS, which could push the nose down on its own. MCAS took its input from a single sensor. In both crashes, that sensor fed it bad data; MCAS kept firing, and the crews couldn't recover.

#### The Problem
Most engineers think of documentation as paperwork that comes after the design. I'd define it differently. Documentation is part of the system itself. It's how what engineers know about a system, including the ways it can go wrong, reaches the people who have to act on it. Like any other part, it needs updating whenever the design changes, and a manual that falls behind the hardware becomes a point of failure.

Look at MCAS with that in mind. Boeing removed the system from the pilot manual and training, and the FAA signed off on the change. Pilots moving to the MAX learned how it differed from the older 737 without once hearing the name MCAS. The people who would have to deal with it in an emergency were the only ones who didn't know it was there.

The manual also fell further behind as the design moved forward. MCAS grew more powerful over the course of development, while the documentation shrank and then vanished. This happened even though test data and Boeing's own engineers had raised concerns about how pilots would handle the system. Those concerns never reached the pilots.

The AOA Disagree alert is the same problem in reverse. The manuals described an alert that didn't actually work on most of the planes, and instead of telling operators, Boeing planned to fix it in a later software update. Whether the manual left something out or promised something that wasn't there, pilots ended up with a false picture of the airplane they were flying.

Money explains both. Boeing rushed the MAX after Airbus launched the A320neo and landed a big order from American Airlines, a long-time Boeing customer. Boeing's main pitch was that 737 pilots could switch to the MAX without simulator training, and it backed that up in writing. Its contract with Southwest Airlines, the largest 737 operator, promised a $1 million rebate per plane if regulators ended up requiring that training. Putting a new flight control system in the manual would have invited exactly that requirement. Boeing chose a faster, cheaper program over pilots knowing how their own airplane worked.

Whether Boeing did wrong depends partly on what you think documentation is for. If it's a compliance record, the manual was complete, since the FAA approved it. If it's a warning, which is how the victims' families would see it, the manual failed because it didn't tell pilots what could kill them. If documentation is a part of the aircraft, then Boeing shipped a plane with a part missing to save money, which no engineer would knowingly do. That part was one paragraph: what MCAS was, that it relied on one sensor, and which switches would shut it off.

#### Ethical Analysis
The people who made this call weren't the ones who bore the risk. Pilots and passengers took on the danger while having the least information and no say in the decision. Four ASME canons apply here. Canon 1 says engineers shall hold paramount the safety, health, and welfare of the public. Canon 4 asks them to serve their employers faithfully while avoiding conflicts of interest. Canon 7 requires public statements to be objective and truthful. Canon 2, which limits engineers to work within their competence, matters because the program's chief project engineer approved MCAS without fully understanding it. If the most senior engineer on the program didn't fully grasp the system, the people deciding whether pilots needed to know about it were working from an incomplete picture.

The main conflict is between Canon 1 and the loyalty side of Canon 4. Leaving MCAS out helped Boeing's business, and the engineers who went along were, narrowly speaking, being faithful employees. But the people deciding whether pilots needed to know worked for the company that would have to pay if the answer was yes, and that is a conflict of interest on its own. Canon 1 should win. Here, a business requirement was locked in before engineering was done, and then they decided which safety findings were acceptable. Once that happens, the safety analysis stops measuring risk and starts defending a sales promise.

The major ethical frameworks all land in the same place. From a consequentialist view, the grounding, compensation, and lost orders cost Boeing far more than the training it was trying to avoid, and that's before counting the lives lost. A duty-based view comes down to informed consent. People can only accept a risk they've been told about, and taking MCAS out of the manual made that impossible. Virtue ethics asks what an honest, courageous engineer would have done: write the concern down, push it up the chain, and refuse to sign off.

Boeing did have a defense. MCAS was supposed to activate only in unusual conditions; pilots were already trained on the runaway stabilizer procedure that would stop it, and no manual can describe every piece of software. That argument doesn't survive the actual design. Because MCAS relied on one sensor, it could activate on a normal flight. Its trim came in bursts, together with stick shaker and airspeed warnings, which looked nothing like the runaway the procedure was written for.

So should Boeing have been allowed to leave MCAS out of pilot documentation? No. The decision violated Canons 1 and 4. After the first crash, Boeing's statements pointed crews to an existing checklist without explaining MCAS, which fell short of Canon 7. Responsibility is shared, though not equally. Engineers who lacked information or authority bear the least, while the leaders who made the training promise and accepted the omission to keep it bear the most.

#### Constraints and Prevention
Luegenbiehl's ninth step asks what made the right action hard to take. Engineers worked in silos, so the people who cut MCAS from the manual may not have known it depended on one sensor. The employees approving it on the FAA's behalf were paid by Boeing, and Boeing and the FAA each assumed the other was checking. These constraints partly excuse engineers who had little power or information. They don't excuse the leaders who set up the silos and applied the pressure.

The tenth step, prevention, should directly address those constraints. Engineers should put concerns in writing and send them to someone with the authority to act. Companies should give each safety-critical system a single owner responsible for its design, its safety analysis, and its pilot documentation, and sales teams shouldn't promise a regulatory outcome before engineering is finished. At the systemic level, Congress acted in 2020. It required disclosure of safety-critical systems, gave the FAA tighter control over its delegates, and protected whistleblowers at manufacturers.

#### Reflection
At my GE Aerospace internship, every daily standup followed the SQDIP format: Safety, Quality, Delivery, Inventory, Productivity. The order wasn't random. It was a small habit, but it made clear to everyone in the room which goal came first when two of them conflicted.

The MAX program flipped that order. Delivery and cost set the terms, and safety had to fit around them, right down to what pilots were allowed to read. Boeing listed safety among its values too, and writing it at the top of a whiteboard is easy. What matters is whether it stays at the top when it costs you something, like when an honest manual puts a contract at risk.

That's the standard I want to hold myself to. As an engineer, my job isn't done when I understand a hazard. It's done when the people who will face that hazard understand it too.

#### References
American Society of Mechanical Engineers. Code of Ethics of Engineers, Society Policy P-15.7. ASME

U.S. House Committee on Transportation and Infrastructure. The Design, Development & Certification of the Boeing 737 MAX, September 2020. Report

U.S. Department of Transportation, Office of Inspector General. Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8, February 23, 2021.

U.S. Senate Committee on Commerce, Science, and Transportation. "Comprehensive Aircraft Certification Reform Legislation Advances to President's Desk," December 22, 2020. Press release

Luegenbiehl Framework, Steps 9 and 10, course handout. Course activity worksheets, Weeks 7 through 9.

---

