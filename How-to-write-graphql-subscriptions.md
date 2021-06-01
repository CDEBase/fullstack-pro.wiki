

1. Write Graphql Service

```
// services.graqphl

"""
 Subscription event for timer
"""
enum TimeTrackerPubSubEvents {
    TimeTrackerCreated
    TimeTrackerUpdated
    TimeTrackerConfigurationUpdate
}

// timerecord.graphql
extend type Subscription {
  SubscribeToTimeTracker(orgNameFilter: string, userId: String): TimeRecord
}


// resolvers

import {withFilter} from 'graphql-subscriptions';

export const resolver = (options) => ({
  ....
  Subscription: {
    SubscribeToOrganizationContext: {
      subscribe: withFilter(
        () => options.pubsub.asyncIterator(ITimeRecordPubSubEvents.TimeRecordCreated),
        async (payload, variables, context: {}) =>
          payload.SubscribeToOrganizationContext.orgId === variables.orgNameFilter &&
          payload.SubscribeToOrganizationContext.userId === variables.userId,
      ),
    },
  },

})

```

/// service file
