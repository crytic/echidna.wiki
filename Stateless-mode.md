Echidna 2.0.1 provides a new testing mode for stateless properties. This is similar to what dapptools and foundry offer. In a nutshell, stateless tests are non-payable functions with one or more parameters. A test is considered failed if it reverts, otherwise it pass.
Finally, if there is a `setUp()` function, then it will be called before running any tests. For instance:

```solidity
contract StatelessTest {
    bool state;

    function setUp() public {
        state = true;
    }

    function testShrinking(bool b) public {
        require(state == b, "invalid state");
    }
}
``` 

To use this mode, create a config file like this:

```yaml
testMode: stateless
seqLen: 1
```

then use echidna with the corresponding contract:

```
$ echidna-test ... --contract StatelessTests --config stateless.yaml
```


Differences with foundry:

* Only [hevm cheat codes are supported](https://github.com/dapphub/dapptools/blob/master/src/hevm/README.md#cheat-codes). This means that `assume(bool)` is not supported, however, we allow to discard tests results using the special revert as in foundry (FOUNDRY::ASSUME):

```solidity
function testFuzzUsingAssume(uint256 x) public {
    require(x > 128, "FOUNDRY::ASSUME");  // if x <= 128, the test will not fail
    ...
}
```

* Currently, the `should_fail` flag (to invert the result of the tests) is not supported, but it will be added in a future release.