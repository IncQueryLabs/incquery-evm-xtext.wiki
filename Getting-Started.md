# Dependencies

* Eclipse Mars Modeling Distribution
* Xtext 2.9 SDK (available from http://download.eclipse.org/modeling/tmf/xtext/updates/composite/releases/ )
* IncQuery 1.1 Release (available from http://download.eclipse.org/incquery/updates-extra/release/ )
 * Select IncQuery SDK
 * Select EMF-IncQuery Viewers Tooling - GEF4 Zest Support

# Initial checkout

After checking out the code base, the mwe workflow of the example language has to be executed (available at com.incquerylabs.evm.xtext.example/src/com/incquerylabs/evm/xtext/example/GenerateExampleLanguage.mwe2); after it compiles, everything should work as expected.

## Examples

The refresh of the call graph [does not always work correctly](http://bugs.eclipse.org/485134), patch available at Gerrit: https://git.eclipse.org/r/#/c/63458/

The repository contains an example project for the call graph viewer (called example language); for the inferred class viewer, generate an xtend example project.