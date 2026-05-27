# What are important metrics for an app?
When tracking the health and success of a mobile application, metrics should be divided into three distinct "buckets": Technical Performance, User Engagement, and Business Growth.

For high-scale apps—especially those involving financial transactions or complex data handling—the focus often shifts toward reliability and seamless flows.

**1. Technical Performance (The "Health" Metrics)**
These metrics ensure the app is stable and responsive. For an engineer, these are the leading indicators of user frustration.

Crash-Free Sessions: The industry gold standard is 99.9%. Anything lower usually triggers an immediate investigation.

App Launch Latency: How long it takes from the "tap" to the first interactive screen. Aim for < 2 seconds.

API Success Rate & Latency: For features like payment processing or UPI integrations, tracking the "Round Trip Time" (RTT) of network calls is critical to prevent timeouts.

Memory Footprint & OOMs: Tracking "Out of Memory" crashes, especially on older devices, ensures the app remains accessible to a wider demographic.

**2. User Experience & Funnel Metrics**
These measure how effectively users move through specific tasks, such as completing a purchase or downloading a file.

Conversion Rate (CVR): The percentage of users who complete a core action (e.g., successful payment vs. initiated payment).

Funnel Drop-off Rate: Identifying exactly where users leave. For example, if 20% of users drop off at the "authentication" step, that indicates a friction point in the UI or a technical bottleneck.

Feature Adoption: What percentage of your active users are actually using the new "Wallet" or "Downloader" utility?

ANR (App Not Responding): Measures UI thread freezes. High ANR rates directly correlate with poor App Store ratings.

**3. Business & Growth Metrics**
These are the metrics leadership teams care about most when deciding on budget and resource allocation.

MAU / DAU (Monthly/Daily Active Users): The primary measure of the app's "stickiness."

Average Revenue Per User (ARPU): Critical for retail and fintech apps to measure the economic value of the user base.

Churn Rate: The percentage of users who uninstall or stop using the app over a period.

Load Success Rate: For retail apps, this measures how often the "Shopping Cart" or "Product Details" page loads successfully without a "Retry" prompt.

# Discuss how you learned and mastered multiple domains and technologies.
Learning has always been my top priority. I have been able to incorporate learning from a variety of ways:
1. Discussion with peers/juniors/seniors -> Most of the times, in a technical or design discussion with peers, we get to learn things. Or we get to know what we don't know so that we can dive in at later point of time.
2. Being part of larger group such as design review group where designs/new problem statements get discussed with larger forum. I got to onboard myself to newRelic by attending Design review group itself.
3. Being active in community discussions. Sometimes, for example when someone asks some question in community. Maybe I know the answer or maybe not. If I know the answer, then I can post my answer in the community. Then someone else also posts some answers which is different from mine. That way I can learn another way to resolve the same problem. If I don't know the answer, then obviously I have a chance of knowing how to solve the problem if someone answers it. 
4. By taking up a new project. Every project has its own nuances and challenges. By working on them, we learn about things such integrations issues, learning about new framework/library, possibility about learning a new domain. One of the project where I got to learn something totally different is Fit in 3D which is about 3D at next level. It has multiple challenges as well.  
5. By self learning.
6. By being an active participant in brown bag sessions.
7. By going through pre-recorded sessions on team-level or org level.

# Challenges faced in project

Security flows - Abide by NPCI Circulars
Error Handling using API sandbox environment and close coordination with backend and mobile and QA as well.
So in my last project, which was launching of UPI payments in Flipkart app, since it was related to payments, it was very cost-sensitive and time-sensitive project. So it was really challenging to cover all edge cases. As there were multiple places where things could go wrong. Onboarding or user registration was a multi-step process, so it could fail at multiple places. Then during payments as well, what happens if money gets debited from the person’s account but transaction did not succeed. Then we were using NPCI library in the native where the we were using multiple API’s of the library. Those API’s could fail we well maybe because something is wrong with the way we are calling their API’s NPCI had also shared  us a list of all the errors that the library could throw.  Then when the user is doing payments, and entering PIN, there also there is a chance to fail. And since this is a cost sensitive project, covering all the edge cases is very important not just for transaction but for security reasons as well.  Therefore to cover all the scenarios, we did multiple brainstorming sessions to list all the edge cases. That is one part of it. Now how do we test it so that actual money don’t get debited, and we can test all the error scenarios. To tackle with this we created API sandbox for preproduction environment. And we made it such that anyone can use the environment and we can also be able to replicate all the error scenarios and check whether the app is showing proper error handling or not. 


**Flipkart UPI -> Adding of entitlement upi-device-validation**
So in Flipkart we use two kinds of apple developer accounts, one is for enterprise distribution and another for app store distribution. We needed to add this particular entitlement called upi-device-validation.
This entitlement is needed to use the api setUpiVerificationCodeSentCompletion which configures the instance of MFMessageViewController with non-editable recipients and body field.

The entitlement can be added from the Apple developer account with only the account holder’s account. While I was able successfully add the entitlement for the app-distribution account with the help of the account holder, adding it for the enterprise account became challenging.  As the option to create a request to add this entitlement was not showing even for the account holder. It posed a serious challenge in our testing as we were not able to generate builds from Jenkins as there is a single codebase for both enterprise and standard account and although we were able to push code to github, Jenkins test builds would fail because of missing entitlement. 

So initially, we were giving builds from locals. But the resolution of the entitlement issue was taking a long time to fix as there were multiple dependencies. So I automated the build process so that our testing could be unblocked. By automated I mean I added a pipeline for our builds in Jenkins so that testing can happen on the standard build itself instead of enterprise. That saved a huge amount of time for us while parallely the entitlement issue was being looked into.

**Fit in 3D**
The project Fit in 3D was about about trying about a very new idea. The idea was to give an idea of storage capacity of a refrigerator or any product which has storage and comes in different sizes.

The project was about keeping items in fridge. The user would tap on the fridge to open the door of the fridge. Then user can choose between prefilling the items in the refrigerator vs choosing a shelf and placing items on the shelf herself. The prefilling of items was done in round robin fashion using random placement for mvp as sequential placement was more challenging. If not prefilling, then user can tap on any shelf to highlight the shelf or bring the shelf to focus. As soon as the shelf was brought in focus, a bottom menu would come up with a list of items to place in that shelf. The items would include common household items that we keep in refrigerator like tomato, mango, beer cans, milk bottle, and other veggies and containers of different sizes. The user was allowed to move the item in the shelf as well. Every part of this project was challenging because it was purely mathematical and calculated steps at every step. And performance was also a key player here. So initially for MVP it was launched in a separate page. For the repeated items I suggested to use clones of items which does not takes extra memory in the project. But using clones has its own challenges, it was not giving correct collision results which is needed for placing the items as it should be placed only at vacent places. And movement of items was also allowed so we needed correct collision results to avoid overlapping of items. I was able to tackle the challenge by using custom 3d cube drawing which would give correct collision results. There were multiple trial and errors in the project and but the way it shaped out really made me happy. I had a wonderful team of backend and one more junior folk who was highly dedicated. I really appreciate how everyone put their effort and made this project possible. It has a lot of engineering challenges. 

One more challenge for me was that I was doing everying using the sdk of Babylon.js and it was not native platform. But ownership and dedication of team made this possible. When it became live, everything was working very smoothly. The design was also very good.

# Explain how you mentor and coach others to improve team performance
In the UPI project, there were 3 juniors also working with me. After doing the initial integration of library myself, I assigned each of the three people modules in the project and asked them to take care of their respective modules. I also encouraged them to ask questions to NPCI team themselves.
1. Code reviews, peer programming, giving constructive feedbacks.
2. Sharing of coding practices, oncall responsibilities.
3. Allowing them to try themselves at first before giving them straight answers.
4. Mentoring is also about sharing design thought process with them.
5. I feel documentation also plays an important role in coaching members.
6. Giving them tasks which can challenge them rather than always giving them tasks which does not increase their learning.
7. If needed, I have also done one-on-one calls with some junior folks who wanted to learn iOS giving them small assignment to try on and having regular checkins.
8. Promoting a culture of knowledge sharing and demoes and sprint retrospectives in team.
# Risk assessment and mitigation in upcoming projects.
Some of the risks can be identified in upcoming projects from our past experiences but that won't cover everything. So to identify risks I generally invite team over a call and we brainstorm for the identifying the risks.
After the risks are identified, we then discuss what can be done to mitigate them.
For example: there was a project which I led called 3D in PP. So basically it was showing of 3D of the product in product page itself. 
From very early on we identified that performance is going to be a risk here as product page itself is very heavy, so things can go wrong and we might face crash or ANRs. And this feature had a lot of sub-features as well. So to mitigate it, we added multiple logs for this. And we also we also introduced feature flags so as it easily control the features within it without deployment. And it did help us as we were faced with ANRs happening for android devices. 

So some possible risks in projects are:
1. team-member going on long leave/ leaving permanently unexpectedly - mitigation could be better documentation, keeping code in git rather than local, frequent knowledge sharing sessions
2. security risks - follow security best practices, Conduct regular security audits; use encryption; security audit in CI/CD pipelines.
3. error scenarios and handling, logging on logging tools.
4. identifying performance bottlenecks - testing on lower end devices


# Demonstrate alignment between your work and broader company goals.
In my last project which was Flipkart UPI I did the below things which I am sure helped company achieve its goals.
1. Created a abstraction layer for the library so that if tomorrow NPCI asks to replace it with a new library, minimal code changes would be needed. This will reduce the time-to-market in future if the library changes.
2. After the initial integration of the library, I had delegated most of the tasks to the team members so that I could focus on the testing and security and project management and pitching in where ever team gets stuck. This allowed me to closely monitor how the security related circulars were being followed so as to mitigate the security risk in production. This also helped me to resolve the blockers which the team was facing. This helped build a robust feature minimising production bugs. 
3. While designing solution keeping the scale of the system in mind

# Discuss how you communicated wider initiatives to leadership teams.
To discuss the wider initiatves, I can directly discuss initially with my manager and then I would create a ppt showing the why impact and then present it the wider forums like Design Review Group where leaders from multiple teams are present. 

# Show how you influence decision-making at higher levels.
So in the labs team, there were three squads and I was the squad lead for the new initiates which would get worked upon and launched in near future.
One of the ways I have been influencing key decision-making is being actively involved in quarterly planning calls. In that call we used to discuss the roadmap for next 2-3 quarters. Only the leads, managers and product teams would be part of that call. The product would mention the priority of each initiate. Then we were given time for tshirt-sizing meaning assigning them how much time that initiative would take based on a ball-park estimate. After that we would meet again and we would derive a number based on tshirt-sizing and priority of the initiative. Then based on how many people were there in the team, we would then select the initiatves that would go live in that quarter. 
After that I would go ahead and assign a POC for each initiative. Then I would get reviewed it with Manager once. Then the POC would be responsible for creating release plan for that initiative and then dev would start.
We would have daily checkins(standups) to discuss progress and blockers. 
In addition to this, I would also be present in a weekly call with our Technical Program Manager(TPM) where we would discuss which initiative is on track and which is in reg flag zone. 

In addition to this, I had also suggested the leadership team to reserve bandwidth for sending important logs to new-relic for existing projects as well which was then approved and we added logs for our existing projects as well. 

# Share lessons learnt from project failures/ improvement areas. How to repeat failures.
Talk about sprint retrospectives and how grooming helps plan better. How we used to have action items to prevent it from happening in future. For example: we can talk about how scope creepe was a major problem in our team and because of which tasks were spilling.
You can also talk about how you maintain a golden set of rules to record your past mistakes or create an SOP for project. Or we can look at previous RCAs. I can also talk about third party dependency or vendor dependency was a major problem in our team called Flipkart Labs.

# How do you handle conflicts with team?
Conflicts generally have happened during two scenarios.
1st being during code reviews and second being during taking technical decisions.

Example of code review:
When I was working on project FitIn3D, everything was done and during code review, a senior member highlighted something very crucial in the code which needed a lot of refactoring to do. While I completely understood it was an important change, but this project was a quick MVP for some new idea which could either succeed or fail. Therefore my thought was to launch it first and then wait fr the AB result and then before adding new features, we could take up this work. The senior was not agreeing to it. Then I had setup a call to discuss this with her with my manager, and then manager also said the same thing. And that's how it got resolved.

Another disagreement happened when we faced an issue on product page for our 3D viewer. So the issue was for some of the pages, we were facing ANR for some lower end devices having less efficient GPUs. We were already using very light weight 3D models optimised in the best way possible. But rendering does require good enough GPU resource. But since our viewer was part of product page, it was making this worse. The team did some performance checks and found out that product page itself was using much GPU even without 3D. Then two approach was suggested one by me and one by my peer. I suggested that we find the root cause ourselves for high GPU usage and my peer suggested that this issue should be looked into by the product page team. And in this case we then discussed in one-on-one that what we should align with a borrowing one POC from PP team who will work together with one of our team members and that way we would have ownership as well as a POC with PP domain contexts helping us will move things faster and more results driven. 

# Share examples of successful team collaboration

UPI is an example of high collaboration project it is a cost sensitive. Especially handing all the edge cases and error scenarios requires team to come together and check all the flows. Therefore, before starting the project, I setup multiple brainstorming sessions to discuss all the test scenarios with QA and the team. During the development phase, my team was facing a blocker where we were not able to use CI/CD for giving build to QA and we had to give build manually. It was a waste of time for everyone in the team. Therefore, I developed a new pipeline in the CI/CD just for our builds so that the build process could be automated and anyone can give build to QA for testing. And during the launch phase I setup the war rooms to identify and fixing the issues, so that things cans happen fast. 

Maybe include example of BBD 
App was crashing for a particular product on product page during native AR during BBD - everybody sitting in the office at night time in a meeting room at 12 am - because of faulty model.
In general also, Big Billion Days is a time during which we would setup war room before start of BBD and test the NFRs. And if an issue is there, we would try the solve the issues during the war-room itself.

# Methods for aligning engineers with team goals
The best thing that works when aligning engineer with team goal is making them part of the goal. 
For example including the whole team pre-planning sessions before the roadmap is locked.
Also, if its a small project, we can assign ownership to each individual.
And if the project is large, then we can break down it in multiple features and make then owner of a particular feature end to end. This will help the individual grow and keep them motivated. With ownership comes a great deal of dedication is what I feel.

Then the sprint rituals like spring grooming, sprint planning, daily standups and biweekly demos at the end of sprint also help align the goals.

# How I ensure technical growth in team members?

1. By providing a safe to fail environment - so that developers can try out new things.
2. Giving them time to try out things.
3. Promoting a knowledge sharing culture. 
4. Design discussion and design reviews.

# Tell me about a time you debugged a production issue

So I had worked on a project called Beauty Virtual try On. We were using a native SDK for it called Modiface. And the library included a lot of static assets. After integration of SDK, the app size was increasing by 4 MB, which would not be allowed by the AppsCore team so I suggested the team to use On demand Resources for the static assets in the library. It was a good choice and the product agreed. And the design changed a bit to show loader on a button when the resources were getting downloaded. The feature was developed and released after proper QA. Then one day we got an email of a product issue where the loader was continuously loading on the button and user was stuck. I asked QA to help replicate the issue. While I was also trying parallely. It was not happening for us. Then we went through the screenshot again and noticed that the device is in low power mode. So I tried again by putting the device to low power mode and then I was able to repro the issue.

So apparantly during low power mode, the ODR download was getting started but paused to save energy. Then I reseached a bit about it and came to know that there is a mode that can be set during downlaoding the resource that tells whats the priority of the resource. It was not high by default.
So I made two changes:
1. Set this mode to high
2. Also set a timeout after which we can show user some error.

# Give an example of a time when you had to make difficult decision with limited information
# Describe a significant technical achievement in your career.