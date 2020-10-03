
First, we'll start with creating the QRC20 token, we're using the openzeppelin ERC20 template for this.

1. Create a dir called "token" and go inside of it 
2. Clone OpenZeppelin contracts from Github: git clone https://github.com/OpenZeppelin/openzeppelin-contracts.git --branch v3.1.0 --single-branch
3. Next, we create a basic token contract as such: 

` // SPDX-License-Identifier: MITpragma solidity ^0.6.0;

 import "./openzeppelin-contracts/contracts/token/ERC20/ERC20.sol";

 contract Token is ERC20 {  

 uint256 private _initialSupply=1000000000*10**18;

 constructor() public ERC20("Token", "TOKEN"){

_mint(msg.sender, _initialSupply);

}}`

4. Make changes as you wish. Supply, name, ticker, decimals are all options to change in the contract. 

5. Install solidity 0.6x 

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/1.jpg)  

6. When finished, compile the contract using `solc` like this: `solc --hashes --abi --bin --allow-paths openzeppelin-contracts --evm-version constantinople token.sol`

7. Copy the **bytecode**, look for it where it says "token.sol", or whatever name you've chosen for the token<img title="" src="https://qiswap.s3.us-east-2.amazonaws.com/addtoken/2.png" alt="" data-align="inline"> 

8. Here we can see it in the sample token "QSW.sol"

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/7.png)

9. Open Qtum-qt and paste the bytecode in "SmartContracts - Create" 

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/8.jpg)

10. Click on "create contract"

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/9.jpg)

11. Contract has been created and deployed

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/10.jpg)

12. Contract is now confirmed and can be viewed in the block explorer

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/11.jpg)

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/12.jpg)

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/13.jpg)

13. Add your token to QiSwap. Click on the token dropdown menu and paste the contract address

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/14.jpg)

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/15.jpg)

14. We can now see QSW available for Swapping

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/16.jpg)

15. Add the token to the wallet used to create the contract

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/17.jpg)

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/19.jpg)

16. Send some funds from the contract wallet to your QiSwap wallet

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/20.jpg)

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/21.jpg)

17. Authorize your token on QiWallet

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/22.jpg)

18. Add liquidity, the as you're the first liquidity provider, you will determine the initial swap price.

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/23.jpg)

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/24.jpg)

19. Liquidity has been added and you can now swap your token for Qtum!. Add liquidity for other pairs to offer more options for traders.

![](https://qiswap.s3.us-east-2.amazonaws.com/addtoken/25.jpg)
