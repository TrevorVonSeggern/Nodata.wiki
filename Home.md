# Welcome to the Nodata wiki!

## NOData - No odata data.

This project is created as an _alternative_ to the implementation of OData _v4_.
There are several problems that this implementation take a different approach than OData's approach:
1. It does not need a separate model definition (edm builder) for your data schema, and a separate internal odata schema.
2. It does not boot strap into the startup by default. All routing is handled by your preferred library/framework.
3. Open, extendable design. If you need a specific implementation for an action, you can make your own class and use just the parts of this library that you need.

## This is a new project and we need contributes!
 - Create a pull request, submit a bug, add documentation/unit tests, add another sample project