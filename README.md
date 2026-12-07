# JTA XAResource Compatibility Quickstarts

**Historical experiment from 2014.** This is the companion Maven scaffold for [jta-xaresource-compatibility-testcases](https://github.com/cs224/jta-xaresource-compatibility-testcases).

It was intended to hold standalone quickstarts that consume released versions of the compatibility test suite. The final 2014 snapshot contains the parent POM and license-header template, but **no active example modules**. The implemented counter examples and their tests had already moved into the main repository's [core-quickstarts directory](https://github.com/cs224/jta-xaresource-compatibility-testcases/tree/main/core-quickstarts).

## Source preservation

This GitHub repository preserves the latest source snapshot with **fresh Git history**; the original commit history has not been imported. Attribution and contact details use `cs224` and `cs224@weisser-zwerg.dev`. The historical build configuration remains.

## Historical toolchain

The POM targets JDK 8 and declares Maven 3.2.1 as its minimum version. It retains the original compiler, test, Eclipse, and license-plugin configuration.

For the actual resource implementations and test suites, start with the [main project](https://github.com/cs224/jta-xaresource-compatibility-testcases). This scaffold has no example tests to run.

## License and contact

The original [Eclipse Public License 1.0](LICENSE.txt) and copyright years are preserved, with the author's attribution presented as `cs224`.

Contact: cs224@weisser-zwerg.dev.
