COVID-19 put us on the fast track to moving most of our training to virtual meetings. We use Microsoft Teams for our online meetings and our Learning Management System is [Cornerstone](https://www.cornerstoneondemand.com/). At the time of development, neither Cornerstone or Microsoft had a Cornerstone-to-Teams connector available. Other companies in similar situations told us they had paid for third party solutions or developed a solution in-house. 

This repository is a "clean" version of the solution we have developed and tested for our organization. 

## Design Decision FAQ
**Q:** Why use a service account with a mailbox to store the meetings?

**A**: At the time of development, Microsoft did not offer the ability to [create Online Meetings](https://docs.microsoft.com/en-us/graph/api/application-post-onlinemeetings?view=graph-rest-1.0&tabs=http) via the confidential client route. Application permissions were not supported. Since this is a headless API, the delegated approach didn't make sense. Microsoft appears to be planning to allow Application creation of Online Meetings in the future, at which point we might want to revisit. Application permissions are, however, available for creating a Calendar Event with the Online Meeting component enabled.

Additionally, the service account provides a very convenient way to store the meeting information for Graph retrieval later. We could certainly have created a SQL or noSQL back-end to store session Id information but as we are already using the service account, we can avoid the additional complexity.


