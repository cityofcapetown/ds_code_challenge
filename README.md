
<img src="img/city_emblem.png" alt="City Logo"/>

# City of Cape Town - SPO: Product Manager – Technical Assessment

*December 2026*

Please answer all the sections and questions below. You may use any resources, including AI tools. If shortlisted, the interview will reference your submission, so make sure the reasoning and responses are your own.

Keep your responses concise and to the point.

## 1. Strategy

### 1.1 Product Strategy

A service request is a tightly scoped request to the City from a resident, asking the City to resolve a significant problem or issue in the physical world (e.g. unblock a sewer, fill in a pothole, mow a verge, etc.).

You are tasked with helping residents understand how well service requests are being attended to within the city, including the ability to monitor the progress of a specific service request.

- Before proposing a solution, how would you unpack this brief? What problem do you think sits behind it, and for whom? What evidence would tell you whether it is a real problem worth solving, and how would you find it out?

- Residents can already log service requests (C3) through the City's website, City app and call centre. They receive a reference number and SMS or email status updates, and can dispute a request that was closed without being resolved. How would that affect whether you build something new, extend what exists, or do something else? (Assume service request data is held in an ERP system, e.g. SAP.)

- Give a 2-paragraph overview of the product you would propose, highlighting its key features. Explain why you chose this option and which alternatives you ruled out.

### 1.2 Prioritisation

Your product has launched. For the next quarter the team has capacity for only one of these requests:

- Water and Sanitation wants an internal dashboard that lets supervisors track overdue requests against service-level targets.

- Urban Mobility (Roads) wants a public map showing every open pothole request.

- The Mayoral Committee wants a monthly ward-by-ward performance ranking.

<!-- -->

- Write a short explanation of your decision: which request you choose, why, what you would tell the two you turned down, and what evidence would change your mind.

### 1.3 Hub vision

- This is one of many products the Data Analytics Hub will deliver for City departments. What would you build once here so that other products can reuse it, and how would you know whether that investment had paid off?

## 2. Design

### 2.1 Product design

- Provide a visual representation of the product that you came up with to communicate service requests to residents (e.g. image of paper drawing, PowerPoint slides, a link to the mock up if it is hosted on the Internet, etc.) with text explaining your design. Rough sketches are fine: we score the reasoning behind your design, not visual polish.

- What are the two most important things you would test with users before building?

## 3. Development

### 3.1 Management

- Bullet point the high-level process steps you would follow over the development and release of the product detailed in 2.1 above, including handover to the team that will operate it.

- Based on your high-level product design and high-level process steps, identify the two biggest risks to the product's success and how you would mitigate each.

### 3.2 Stakeholder engagement

- How do you manage the stakeholder engagement processes over the course of the development of a product, and what is your preferred method for engaging stakeholders?

- A department head tells you their staff will not update service request statuses in SAP (e.g. acknowledged, work scheduled, at site, resolved, etc.) any faster just because residents can now see them. Your product depends on those updates. What do you do?

- Other than residents, which two stakeholders will be hardest to get on board with your product, and why? How would you win their support?

## 4. Analysis

### 4.1 Metrics

- Based on your product, what high level, single value metric would you use to communicate to residents how well service requests are being dealt with across the City of Cape Town? Define it precisely and explain how you treat requests that are still open, duplicates, and requests closed without being resolved.

- Service delivery performance (as measured by your high level metric) in a specific area in the city regressed by 30%. In an ideal world, what data would you look at to try to isolate the issue?

- Appendix A is an October extract from the area where performance regressed. What do you notice, and what would you check next?

## 5. Technical

### 5.1 Algorithm

- Write a pseudocode function (bullet point human-readable logic steps) to remove duplicate service requests, i.e. multiple service requests that were logged for the same issue in the real world. For the purposes of this question, presume that you only have the date and time when the request was created and closed; the request type and geospatial location.

- Can you think of any conditions under which your algorithm above would fail, or not achieve the desired result?

- Apply your function to Appendix A: which requests would it merge, and would any of those merges be wrong?

### 5.2 Technical trade-off

- The data engineer says real-time status updates from SAP need a new integration (about 3 months). A nightly batch feed is ready now. Which would you launch with, and what would you tell residents? What is the main risk of your choice?

### 5.3 AI product

The City wants to use AI to read residents' free-text descriptions of service requests and route each one to the right department automatically. A model was tested on 2,000 past requests that call-centre agents had already routed. It matched the agents' routing 92% of the time overall: 95% for requests written in English, 81% for Afrikaans and 68% for isiXhosa. Its most common error was sending water leaks to Sanitation (about 1 in 7 water leaks).

- How would you decide whether it is good enough to launch? What could go wrong, and for whom? What would you monitor once it is live?

## 6. Your process

- How did you decide whether to use AI tools for this assessment and, if you did, how did you use them? (max 150 words)

- If you used AI, give one example where you changed or rejected something an AI tool suggested, and why.

## Submission Guidelines
* Create a GitHub repository which will contain all information for your submission.
* Consolidate all your answers into a single structured document (PDF or Markdown).
* Include visuals or diagrams if they help communicate your ideas.
* Email the repository link to us.

## Contact
You can contact megan.steytler@capetown.gov.za for any questions on the above.

## Appendix A: Service request extract (October, one ward)

A blank closed_at means the request was still open at that time. Channel is how the request was logged; status is its SAP status when the extract was taken (Completed, Cancelled or Open). Service-level targets are in Table A2. All records are fictional.

**Table A1: Service requests, ward X, October 2026**

| request_id | request_type             | channel     | created_at       | closed_at        | status    | lat      | lon     |
|------------|--------------------------|-------------|------------------|------------------|-----------|----------|---------|
| R1001      | Illegal dumping          | Internet    | 2026-10-02 09:15 |                  | Open      | -33.9471 | 18.4702 |
| R1002      | No power                 | Call centre | 2026-10-02 18:40 | 2026-10-02 20:55 | Completed | -33.9402 | 18.4719 |
| R1003      | Sewer blockage           | Internet    | 2026-10-03 08:12 | 2026-10-03 15:40 | Completed | -33.9385 | 18.4732 |
| R1004      | Sewer blockage           | Call centre | 2026-10-03 08:47 | 2026-10-03 15:41 | Completed | -33.9387 | 18.4735 |
| R1005      | Sewer blockage           | Internet    | 2026-10-03 09:30 | 2026-10-03 15:41 | Completed | -33.9384 | 18.4730 |
| R1006      | Damaged bin              | Internet    | 2026-10-05 07:30 | 2026-10-09 13:20 | Completed | -33.9433 | 18.4776 |
| R1007      | Pothole                  | Internet    | 2026-10-05 10:02 |                  | Open      | -33.9412 | 18.4801 |
| R1008      | Pothole                  | Call centre | 2026-10-06 14:20 | 2026-10-06 14:21 | Completed | -33.9412 | 18.4801 |
| R1009      | Streetlight out          | Internet    | 2026-10-07 19:05 | 2026-10-29 11:00 | Completed | -33.9450 | 18.4688 |
| R1010      | Water leak               | Internet    | 2026-10-08 14:30 | 2026-10-09 00:00 | Completed | -33.9418 | 18.4744 |
| R1011      | Water leak               | Call centre | 2026-10-09 09:05 | 2026-10-13 15:30 | Completed | -33.9391 | 18.4790 |
| R1012      | Sewer blockage           | Internet    | 2026-10-09 21:40 | 2026-10-12 10:15 | Completed | -33.9440 | 18.4692 |
| R1013      | Pothole                  | Subcouncil  | 2026-10-12 07:55 |                  | Open      | -33.9413 | 18.4803 |
| R1014      | Other                    | Email       | 2026-10-14 16:30 | 2026-10-14 16:32 | Completed | 0.0000   | 0.0000  |
| R1015      | Illegal dumping          | Subcouncil  | 2026-10-15 10:02 |                  | Open      | -33.9466 | 18.4711 |
| R1016      | Streetlight out          | Subcouncil  | 2026-10-15 10:09 | 2026-10-29 11:00 | Completed | -33.9467 | 18.4716 |
| R1017      | Overgrown verge          | Subcouncil  | 2026-10-15 10:17 | 2026-10-30 14:45 | Completed | -33.9467 | 18.4721 |
| R1018      | Streetlight out          | Subcouncil  | 2026-10-15 10:24 | 2026-10-29 11:00 | Completed | -33.9468 | 18.4727 |
| R1019      | Pothole                  | Subcouncil  | 2026-10-15 10:38 |                  | Open      | -33.9469 | 18.4733 |
| R1020      | Blocked stormwater drain | Subcouncil  | 2026-10-15 10:51 | 2026-10-27 08:30 | Completed | -33.9470 | 18.4738 |
| R1021      | Illegal dumping          | Subcouncil  | 2026-10-15 11:06 | 2026-10-15 11:10 | Cancelled | -33.9466 | 18.4711 |
| R1022      | Water leak               | Internet    | 2026-10-16 08:20 |                  | Open      | -33.9391 | 18.4790 |
| R1023      | Other                    | Internet    | 2026-10-17 12:44 | 2026-10-21 09:30 | Completed | -33.9429 | 18.4712 |
| R1024      | Sewer blockage           | Internet    | 2026-10-18 06:40 | 2026-10-18 13:15 | Completed | -33.9386 | 18.4733 |
| R1025      | Damaged bin              | Internet    | 2026-10-19 07:58 | 2026-10-23 10:05 | Completed | -33.9447 | 18.4763 |
| R1026      | Damaged bin              | Call centre | 2026-10-19 08:31 | 2026-10-23 10:06 | Completed | -33.9447 | 18.4763 |
| R1027      | Water leak               | Call centre | 2026-10-20 11:11 | 2026-10-19 09:00 | Completed | -33.9399 | 18.4755 |
| R1028      | Water leak               | Internet    | 2026-10-20 11:30 |                  | Open      | -33.9399 | 18.4755 |
| R1029      | No power                 | Internet    | 2026-10-21 17:20 | 2026-10-21 19:05 | Completed | -34.0512 | 18.6294 |
| R1030      | Streetlight out          | Call centre | 2026-10-22 20:10 | 2026-10-29 11:00 | Completed | -33.9451 | 18.4690 |
| R1031      | Burst pipe               | Call centre | 2026-10-24 06:48 | 2026-10-24 19:30 | Completed | -33.9425 | 18.4760 |
| R1032      | No water                 | Internet    | 2026-10-24 07:02 | 2026-10-24 19:45 | Cancelled | -33.9431 | 18.4752 |
| R1033      | No water                 | Call centre | 2026-10-24 07:10 | 2026-10-24 19:45 | Cancelled | -33.9420 | 18.4771 |
| R1034      | No water                 | Internet    | 2026-10-24 07:26 | 2026-10-24 19:45 | Cancelled | -33.9436 | 18.4766 |
| R1035      | No water                 | Internet    | 2026-10-24 07:41 | 2026-10-24 19:46 | Cancelled | -33.9414 | 18.4749 |
| R1036      | Burst pipe               | Internet    | 2026-10-24 07:55 | 2026-10-24 19:46 | Cancelled | -33.9426 | 18.4761 |
| R1037      | No water                 | Call centre | 2026-10-24 08:20 | 2026-10-24 19:46 | Cancelled | -33.9419 | 18.4758 |
| R1038      | No water                 | Email       | 2026-10-24 09:05 | 2026-10-25 09:10 | Completed | -33.9438 | 18.4745 |
| R1039      | No water                 | Internet    | 2026-10-24 11:40 |                  | Open      | -33.9441 | 18.4779 |
| R1040      | Streetlight out          | Internet    | 2026-10-25 19:30 | 2026-10-29 11:00 | Completed | -33.9453 | 18.4695 |
| R1041      | Sewer blockage           | Internet    | 2026-10-27 07:20 | 2026-10-27 12:05 | Completed | -33.9385 | 18.4733 |
| R1042      | Streetlight out          | Call centre | 2026-10-27 18:15 | 2026-10-27 22:10 | Completed | -33.9409 | 18.4807 |
| R1043      | Overgrown verge          | Internet    | 2026-10-28 10:10 |                  | Completed | -33.9437 | 18.4688 |
| R1044      | Other                    | Email       | 2026-10-28 15:00 | 2026-10-28 15:01 | Completed | 0.0000   | 0.0000  |
| R1045      | Pothole                  | Internet    | 2026-10-29 13:10 | 2026-10-29 13:11 | Completed | -33.9412 | 18.4802 |
| R1046      | Illegal dumping          | Internet    | 2026-10-30 08:45 |                  | Open      | -33.9458 | 18.4729 |
| R1047      | Streetlight out          | Internet    | 2026-10-31 10:20 |                  | Open      | -33.9404 | 18.4762 |
| R1048      | Damaged bin              | Call centre | 2026-10-31 16:05 |                  | Open      | -33.9427 | 18.4699 |

**Table A2: Service-level targets (illustrative)**

| request_type             | target to close |
|--------------------------|-----------------|
| Sewer blockage           | 24 hours        |
| Burst pipe               | 24 hours        |
| No water                 | 24 hours        |
| Water leak               | 48 hours        |
| No power                 | 4 hours         |
| Streetlight out          | 7 days          |
| Pothole                  | 7 days          |
| Blocked stormwater drain | 7 days          |
| Illegal dumping          | 7 days          |
| Damaged bin              | 5 working days  |
| Overgrown verge          | 14 days         |
| Other                    | No target       |

