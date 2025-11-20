# base2
Deploying a Token Faucet on Base
# Token Faucet on Base  
Use this simple faucet contract for test tokens.
pragma solidity ^0.8.20;

contract Faucet {
    function drip(address to) external {
        payable(to).transfer(0.01 ether);
    }
}
