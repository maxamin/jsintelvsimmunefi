> For the complete documentation index, see [llms.txt](https://build.sovryn.com/builder-portal/llms.txt). Markdown versions of documentation pages are available by appending `.md` to page URLs; this page is available as [Markdown](https://build.sovryn.com/builder-portal/smart-contracts/lending-and-margin-trading-protocol.md).

# Sovryn Protocol

This is the lending, borrowing and margin trading protocol. It connects to the loan tokens (aka lending pools) and the AMM.

<figure><img src="https://2753478592-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FeTZFplyhxCin9IX3EC9X%2Fuploads%2FAqaLFWrY9l9M3tlGdZrG%2Fprotocol.png?alt=media&amp;token=d5d3c5c5-c28d-4438-9c98-0873922fcde6" alt=""><figcaption><p>The Sovryn Protocol and its connection to other parts of the system.</p></figcaption></figure>

The user interacts with the loan token contracts (aka lending pools) in order to borrow or margin trade. The lending pools provide the loan and open a position on the Sovryn Protocol. The Sovryn Protocol is responsible for holding the collateral and swap between the collateral and loan currency on the AMM. It also provides the interface to modify existing positions.&#x20;

The source code resides in our [github](https://github.com/DistributedCollective/Sovryn-smart-contracts/).

This builder portal focuses on the most relevant functionality. A complete documentation of all contracts and their functions can be found [here](https://github.com/DistributedCollective/Sovryn-smart-contracts/tree/development/docs).&#x20;
