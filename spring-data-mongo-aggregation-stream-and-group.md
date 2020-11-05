spring mongo group 방법


`@Document`
`@Data`
`@AllArgsConstructor`
`public static class UserEventParticipationIdGroupByServiceId {`

    `@Id`
    `private String id;`

    `private List<UserEventParticipation.UserEventParticipationId> userId;`

    `public List<Long> getMemberNos(){`
        `return this.getUserId().stream().map( u -> u.getUser().getMemberNo()).collect(Collectors.toList());`
    `}`

`}`

`public CloseableIterator<UserEventParticipationIdGroupByServiceId> getReservationPushTarget(final Long eventNo) {`

    `return mongoOperations.aggregateStream(`
            `newAggregation(`
                    `Aggregation.match(where(EVENT_NO).is(eventNo).and(STATUS).is(ParticipationStatus.PARTICIPATING)),`
                    `Aggregation.group("id.user.serviceId").addToSet("id").as("userId")`
            `).withOptions(new AggregationOptions(true, false, 1000)),`
            `UserEventParticipation.class,`
            `UserEventParticipationIdGroupByServiceId.class);`

`}`
