#### policy: Move global package limits to struct in policy/settings

- [branch](https://github.com/jnewbery/bitcoin/tree/2019-10-getpackagelimits1)

#### validation/net processing: remove the BlockChecked validation interface method

Replace it with BlockFailedValidation().

The only reason we need a BlockChecked with successful validation is for choosing high-bandwidth compact block providers. We could easily do that in the UpdatedBlockTip() callback.

- [branch](https://github.com/jnewbery/bitcoin/tree/2019-11-remove-block-checked)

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

#### Rename `PoissonNextSend()`

Rename, move and comment `PoissonNextSend()` and `PoissonNextSendInbound()`.

- [branch](https://github.com/jnewbery/bitcoin/tree/2021-12-rename-poisson)