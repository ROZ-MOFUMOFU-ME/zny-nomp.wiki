The explosion block displays the following text and cannot be paid normally

2020-05-24 02:58:57 [Payments] [lightningcash-gold] Daemon reports invalid transaction: 09bb3e96e6c5727453a4c6ac42605a59300766f60798e18c88f23e32bc57f92d 2020-05-24 02:58:57 [Payments] [lightningcash-gold] Moving shares from orphaned block 5214322 to current round.


--------------------



Hi,
When using the new Lightningcash, you have found that the pool address must be a P2PKH address.
To create the pool address, use the following command
lightningcach-cli getnewaddress "" "legacy"
I hope this will probably work.