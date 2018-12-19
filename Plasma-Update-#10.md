**[Plasma Update #10 - December 17, 2018](https://www.reddit.com/r/omise_go/comments/a776en/plasma_update_10_part_1_december_17_2018/)**

***

This post covers production only - the research update wasn’t ready for press time so we’ll be posting that tomorrow.

It’s dash to the holidays - and it’s been a productive sprint and we’re trying to get as much done as we can before the new year.

After all the refactoring, we’ve implemented the More Viable Plasma in-flight exit for ETH in our root chain contracts. This is a big step forward for us, as it clears a major hurdle toward integration. With this out of the way, integration of the child chain and watcher with the updated contract can now move forward.

We’ve also finalized our updated child chain and watcher APIs so that they are both internally consistent and consistent with the eWallet. We now have a consistent OmiseGO-styled API format across all our services. This will make integration faster, easier, and generally more pleasant to work with.

The rebuild of the internal testnet is on track to be finished this week. We now have the entire tool chain in place to easily deploy new iterations of the network, along with all the needed production support services such as metrics, telemetry, alerts, and logging. This testnet will be made available to early partners immediately. We will initially deploy Minimal Viable Plasma; this will be a relatively small window while we prove out all of our tooling. Once all the feature development finishes for More Viable Plasma, we’ll quickly upgrade the testnet (still internal) to MoreVP - this is the version that, once we’re satisfied with it, goes on to become the public testnet.

That takes us right into the next year. From everyone on the plasma team, we wish everyone a happy holiday season, whatever you might choose to celebrate!
