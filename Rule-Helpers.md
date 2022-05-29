Basketry Rules enforce certain API design guidelines. A Rule is a function that takes a `Service` object and returns an array of `Violation` objects. If no rule violations are found, the array will be empty).

``` ts
type Rule = (
  /** The Intermediate Representation (IR) of the service */
  service: Service,
  /**
   * The path to the source SDL on the file system. This path is used for
   * generating Violations that point to a specific range within the original SDL file.
   */
  sourcePath: string,
  /** Options passed only to this rule */
  options?: any,
) => Violation[];
```

A rule can examine any part of a Service; however, it's best practice for rules to be focused in scope. Rules that do one thing and one thing well are much easier to reuse and compose with other rules. For this reason, Basketry provides helper functions for creating rules tailored to specific parts of the wholistic service representation.

## `combineRules`

Combines multiple rules together into a single rule. Rule codes from the original rules a preserved.

Example:

``` ts
import { combineRules } from 'basketry';

import parameterPluralizationRule from '@basketry/rules/lib/parameter-pluralization';
import propertyPluralizationRule from '@basketry/rules/lib/property-pluralization';

const descriptionRule = combineRules(
  parameterPlurlaizationRule,
  propertyPlurlaizationRule,
);

export default descriptionRule;
```

## `interfaceRule`

This function creates rules that run once for each Interface in the Service. The rule context also contains a reference to the containing service just in case your rules needs to access it.

If your rule does not find a violation, then return `undefined` and the result will be ignored.

```ts
interface InterfaceRuleContext {
  service: Service;
  interface: Interface;
  sourcePath: string;
  options: any;
}

function interfaceRule(
  rule: (context: InterfaceRuleContext) => Violation | undefined,
): Rule
```

Example usage:

```ts
import { methodRule } from 'basketry';

const interfaceNameLength = interfaceRule(({ interface: int, sourcePath }) => {
  if (int.name.length < 5) {
    return {
      code: 'custom/interface-name-length',
      severity: 'error',
      message: 'Interface name must be at least 5 characters in length.',
      range: decodeRange(null),
      sourcePath,
    };
  }
});
```

## `methodRule`

This function creates rules that run once for each Method in the Service. The rule context also contains a reference to the containing service and interface just in case your rules needs to access them. If the Method has HTTP protocol information (such as a path and HTTP verb) then it will be included in the context as well.

If your rule does not find a violation, then return `undefined` and the result will be ignored.

```ts
interface MethodRuleContext {
  service: Service;
  interface: Interface;
  method: Method;
  httpMethod?: MethodSpec;
  sourcePath: string;
  options: any;
}

function methodRule(
  rule: (context: MethodRuleContext) => Violation | undefined,
): Rule
```

Example usage:

```ts
import { methodRule } from 'basketry';

const methodNameRule = methodRule(({ method, httpMethod, sourcePath }) => {
  if (httpMethod?.verb?.value === 'get' && !method.name.value.startsWith('get')) {
    return {
      code: 'custom/method-name-http-get',
      severity: 'error',
      message: 'HTTP GET method names must start with "get"',
      range: decodeRange(method.name.loc),
      sourcePath,
    };
  }
});
```

## `httpPathRule`

This function creates rules that run once for each HTTP Path defined in the Service. The rule context also contains a reference to the containing service and interface just in case your rules needs to access them.

If your rule does not find a violation, then return `undefined` and the result will be ignored.

```ts
interface HttpPathRuleContext {
  service: Service;
  interface: Interface;
  httpPath: PathSpec;
  sourcePath: string;
  options: any;
}

export function httpPathRule(
  rule: (context: HttpPathRuleContext) => Violation | undefined,
): Rule
```

Example usage:

```ts
import { httpPathRule } from 'basketry';

const httpPathLength = httpPathRule(({ httpPath, sourcePath }) => {
  if (httpPath.path.value.length > 100) {
    return {
      code: 'custom/http-path-length',
      severity: 'error',
      message: 'HTTP path name must not be longer than 100 characters.',
      range: decodeRange(httpPath.path.loc),
      sourcePath,
    };
  }
});
```