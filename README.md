# SimpleCalculator.sol
How to deploy a contract on Base Chain SimpleCalculator.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleCalculator {
    function add(uint a, uint b) public pure returns (uint) {
        return a + b;
    }

    function multiply(uint a, uint b) public pure returns (uint) {
        return a * b;
    }
}
