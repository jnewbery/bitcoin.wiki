#### policy: Move global package limits to struct in policy/settings

- [branch](https://github.com/jnewbery/bitcoin/tree/2019-10-getpackagelimits1)

#### validation/net processing: remove the BlockChecked validation interface method

Replace it with BlockFailedValidation().

The only reason we need a BlockChecked with successful validation is for choosing high-bandwidth compact block providers. We could easily do that in the UpdatedBlockTip() callback.

- [branch](https://github.com/jnewbery/bitcoin/tree/2019-11-remove-block-checked)

Also see [2021-07-hb-in-block-connected](https://github.com/jnewbery/bitcoin/tree/2019-11-remove-block-checked/2021-07-hb-in-block-connected)

#### net processing: Tidy up transaction processing

Extract functionality into `ProcessTx()` and tidy up.

- [branch](https://github.com/jnewbery/bitcoin/tree/2020-07-process-tx)

#### validation: Remove ConnectTrace and PerBlockConnectTrace

- [branch](https://github.com/jnewbery/bitcoin/tree/2019-11-remove-connect-trace)

See https://github.com/bitcoin/bitcoin/pull/17562 and https://github.com/bitcoin/bitcoin/pull/18685

#### consensus: Don't add spent coins to the cache

- [branch](https://github.com/jnewbery/bitcoin/tree/2020-04-not-spent-and-fresh)
- [PR](https://github.com/bitcoin/bitcoin/pull/18746)

#### Make a generic templated GenericSaltedSipHasher

- [branch](https://github.com/jnewbery/bitcoin/tree/2021-01-generic-hasher)

#### Make `AddrInfo::GetTriedBucket()`, `AddrInfo::GetNewBucket()` and `AddrInfo::GetBucketPosition()` members of `AddrManImpl()`

Currently, we call `AddrInfo::GetTriedBucket()|GetNewBucket()|GetBucketPosition()` and pass in addrman's key and asmap. Instead, those functions should be members of `AddrManImpl`, and take a `const AddrInfo&` as a parameter. We could also make `GetTriedBucket()` and `GetNewBucket()` return a `std::pair` of `(bucket, position)`, since both pieces of data are always required.

Requires quite a lot of updates to the tests.

- [commit](https://github.com/jnewbery/bitcoin/commit/7d02625de082d539956e1689d73410a1deedea90) (requires significant rebase since it was implemented before addrman used a pimpl)

#### Remove the cached local start height from net processing

- [branch](https://github.com/jnewbery/bitcoin/tree/2020-06-my-starting-height)

#### Rename uint256 to b256

uint256 isn't really an int, it's a binary blob. Rename it to `b256` to make that more obvious. Then rename `arith_uint256` to `uint256`.

See https://github.com/bitcoin/bitcoin/blob/6d859cbd794a36ed1c0c72324a4ec54d029b3d3b/src/uint256.h#L120-L122.

#### Only disconnect nodes through a public Disconnect() method on CNode

Also make fDisconnect private. This ensures that disconnections are always logged.

- [branch](https://github.com/jnewbery/bitcoin/tree/2020-12-log-disconnect)

#### Tidy up the NetEventsInterface public methods

- [branch](https://github.com/jnewbery/bitcoin/tree/202202_netevents)

#### Improve txorphanage tests

- [branch](https://github.com/jnewbery/bitcoin/tree/202202_orphanage_tests)

#### Add unit tests for PeerManagerImpl

- [branch](https://github.com/jnewbery/bitcoin/tree/202202_virtualize_connman)

#### Use a dispatch table to process messages in net_processing

- [branch](https://github.com/jnewbery/bitcoin/tree/2020-12-process-message-template)

#### Move CNodeStats and PeerStats into their own header file

- [branch](https://github.com/jnewbery/bitcoin/tree/2021-01-stats)

#### Start using m_mutex_message_handling for net_processing data

Based on https://github.com/bitcoin/bitcoin/pull/21527

- [branch](https://github.com/jnewbery/bitcoin/tree/2021-05-use-mutex-message-handling)

#### Collect all addr relay state into a data structure

- [version 1](https://github.com/jnewbery/bitcoin/tree/2021-08-addr-relayer)
- [version 2](https://github.com/jnewbery/bitcoin/tree/2021-08-addr-relayer-alternative). This leaves m_wants_addrv2 inside the Peer struct since peers may send sendaddrv2 even if they dont participate in address relay.