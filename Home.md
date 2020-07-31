# Additional Info
## Design Decision FAQ
**Q:** Why use a service account with a mailbox to store the meetings?

**A**: At the time of development, Microsoft did not offer the ability to [create Online Meetings](https://docs.microsoft.com/en-us/graph/api/application-post-onlinemeetings?view=graph-rest-1.0&tabs=http) via the confidential client route. Application permissions were not supported. Since this is a headless API, the delegated approach didn't make sense. Microsoft appears to be planning to allow Application creation of Online Meetings in the future, at which point we might want to revisit. Application permissions are, however, available for creating a Calendar Event with the Online Meeting component enabled.

Additionally, the service account provides a very convenient way to store the meeting information for Graph retrieval later. We could certainly have created a SQL or noSQL back-end to store session Id information but as we are already using the service account, we can avoid the additional complexity.


