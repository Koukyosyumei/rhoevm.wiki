# 2024-08-phi

- [Repo](https://github.com/code-423n4/2024-08-phi)
- [Report](https://code4rena.com/reports/2024-08-phi)

Phi Protocol is an open credentialing protocol to help users form, visualize, showcase their onchain identity. It incentivizes individuals to index blockchain transaction data as onchain credential blocks, curate them, host the verification process, and mint onchain credential contents.

## High Risk

### [[H-01] Signature replay in signatureClaim results in unauthorized claiming of rewards](https://github.com/code-423n4/2024-08-phi-findings/issues/254)

```javascript
    /// @notice Claims a art reward using a signature.
    /// @param signature_ The signature of the claim data.
    /// @param encodeData_ The encoded claim data.
    /// @param mintArgs_ The minting arguments.
    function signatureClaim(
        bytes calldata signature_,
        bytes calldata encodeData_,
        MintArgs calldata mintArgs_
    )
        external
        payable
        whenNotPaused
    {
        (uint256 expiresIn_, address minter_, address ref_, address verifier_, uint256 artId_,, bytes32 data_) =
            abi.decode(encodeData_, (uint256, address, address, address, uint256, uint256, bytes32));
        .
        .
        .
    }
```

Notice the fragment uint256 artId_,, bytes32 data_: in between of artId and data_ there is the encoded chainId, which is ignored.  As a result, the signature obtained for one chain can be reused for multiple chains. As PhiFactory and art contracts on multiple chains are independent, the artId referring to some cheap artwork on one chain, may refer on another chain to a very valuable artwork; claiming this artwork without proper authorization leads to direct loss of funds.

### [[H-02] Signature replay in createArt allows to impersonate artist and steal royalties](https://github.com/code-423n4/2024-08-phi-findings/issues/70)

```javascript
    /// @notice Creates a art.
    /// @param signedData_ The signed art data.
    /// @param signature_ The signature of the signed art data.
    /// @param createConfig_ The art creation configuration.
    /// @return The address of the created art contract.
    function createArt(
        bytes calldata signedData_,
        bytes calldata signature_,
        CreateConfig memory createConfig_
    )
        external
        payable
        nonReentrant
        whenNotPaused
        returns (address)
    {
        _validateArtCreationSignature(signedData_, signature_);
        (, string memory uri_, bytes memory credData) = abi.decode(signedData_, (uint256, string, bytes));
        ERC1155Data memory erc1155Data = _createERC1155Data(artIdCounter, createConfig_, uri_, credData);
        address artAddress = createERC1155Internal(artIdCounter, erc1155Data);
        artIdCounter++;
        return artAddress;
    }
```

Loss of funds as anyone can frontrun the createArt transaction, reusing the original signature but supplying their own config. As a result, the artist, the royalties recipient, as well the the royalty BPS can be set arbitrarily, leading to stealing the royalties from the artist and achieving other impacts.