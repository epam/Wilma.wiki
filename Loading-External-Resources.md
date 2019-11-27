## External Classes those can be loaded/used by Wilma - requires to implement specific [interfaces](https://github.com/epam/Wilma/wiki/DEV,-Interfaces)
*   ConditionChecker
*   TemplateGenerator
*   ResponseFormatter
*   Request/ResponseInterceptor

These classes can be uploaded from:

*   the UI on the `http://wilmahost:wilmaport/stubconfig/` page on the separate tabs.
*   sending a GET or POST request to one of the following with the class, based on the **class type**:

    *   `http://wilmahost:wilmaport/admin/stub/conditionchecker`
    *   `http://wilmahost:wilmaport/admin/stub/responseformatter`
    *   `http://wilmahost:wilmaport/admin/stub/template`
    *   `http://wilmahost:wilmaport/admin/stub/interceptor`

External classes can also be loaded by using three different methods:

## 1) Classes without package

You can place precompiled class files - those do not have package information - in the appropriate Wilma config folder and they will be used after startup or just upload them at runtime.

**Identifier** inside a _StubConfig_: (simple) class name as the value of the appropriate attribute.

Using the same **identifier** in multiple places will result in using the same instance of the class.

## 2) Classes with package but not in a jar

You have to either create its folder structure based upon its package in the Wilma config folder by hand and place the class there before startup or upload them at runtime and let Wilma create the folder structure for itself.

This has to be done only once, on subsequent runs Wilma should find the class.

**Identifier** inside a _StubConfig_: simple class name or fully qualified class name. When using the simple class name it's important to ensure that it identifies the class uniquely.

Using the same **identifier** in multiple places will result in using the same instance of the class.

## 3) Classes in jar
You can place these in the appropriate Wilma jar config folder and they will be used after startup or just upload the jar file at runtime.

**Identifier** inside a _StubConfig_: fully qualified class name or a prefix of their package name.

In case of using the prefix the user has to ensure that:
- the **type** of the _external class_ and the prefix identifies the class uniquely
- even among the internal Wilma classes of the specific **type**

If the given prefix doesn't identify it uniquely, then Wilma may use another class than what the user expects. Two things can happen:

1.  If a class was already loaded with the same **identifier** and **type** then the user will get the same instance of that class.
2.  Otherwise, it isn't defined which class instance the user will get.

Jars can be uploaded from the UI on `http://wilmahost:wilmaport/stubconfig` page on the jar tab or from sending a GET or POST request to `http://wilmahost:wilmaport/admin/stub/jar` with the jar.

## Other URLs

Requesting the external classes and jars that are currently in Wilma, in JSON format, is possible based on the following URL:

  `http://wilmahost:wilmaport/config/public/stubconfig?type=[specific-type]`

where [specific-type] is:

*   condition-checker
*   response-formatter
*   template
*   interceptor
*   jar

## Changes from version 1.x to 2.x
The `TemplateFormatter` that is used before version 2.x has been replaced by `ResponseFormatter` in version 2.0.