# Principal Token

Principal Token (PT) is minted at a 1:1 ratio with the underlying assets. Holding PT signifies ownership of the principal and entitles the holder to interest earnings. The interest is distributed as a rebase, increasing the amount of PT the user holds.

Although the Vault is divided into multiple Epochs over time, PT holders do not need to take any action. The protocol will automatically continue at the end of each Epoch.

### Withdraw Underlying Assets <a href="#withdraw-underlying-assets" id="withdraw-underlying-assets"></a>

Users can initiate the process when they want to withdraw their underlying assets. Each PT corresponds to an equal amount of the underlying asset. Upon a successful request, users will not receive the underlying assets immediately; instead, they can view the amount being redeemed under 'Pending Requests'. After the current Epoch ends, users can then proceed with the claim.

PTs in 'Pending Requests' still accrue interest. A redemption fee is charged, and the default rate is 0.5%, which can be adjusted through governance in the future.
