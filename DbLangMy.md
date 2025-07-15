`DbLangMy` is a class containing a collection of methods for generating/transforming SQL statements to be executed by a MariaDB server.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLangMy` or its descendant is available as `.lang` property of each [DbClientMy](DbClientMy) object.

# Methods

## `quoteName`
Quotes the given `name` according to with backticks, escaping `'``'` as `'````'`.
