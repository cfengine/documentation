---
layout: default
title: classes
aliases:
  - "/reference-promise-types-classes.html"
---

[Classes][classes] promises may be made in any bundle. Classes defined by
classes type promises in `common` bundles are `namespace` (aka global) scoped by
default.

```cf3
bundle common g
{
  classes:
    "one" expression => "any"; # always defined
    "two"; # always defined
    "client_network" expression => iprange("128.39.89.0/24");
}
```

**Notes:**

- The promiser is automatically canonified when classes are defined.
- Classes are not automatically canonified when checked.

{{< CFEngine_include_example(class-automatic-canonificiation.cf) >}}

- The terms `class` and `context` are sometimes used interchangeably.
- The following attributes are used to make a complete promise.
  - and
  - expression
  - dist
  - or
  - not
  - xor
  - none

If you omit all of them, the class is always defined (as if you said `expression
=> "any"`).

For example, the following promise defines the class `web` when a file exists:

```cf3
bundle agent example
{
  classes:
    "web" if => fileexists("/etc/httpd/httpd.conf");
}
```

**History:** The context attributes `expression`, `and`, `or`, `not`, `xor`,
`dist` were made optional in CFEngine 3.9.0. Before that, one of them was
required. So the following examples were the valid equivalents of the example
above before 3.9.0:

```
bundle agent example
{
  classes:
      "web"
        expression => fileexists("/etc/httpd/httpd.conf");

      "webserver"
        expression => "any",
        if => fileexists("/etc/httpd/httpd.conf");
}
```

---

## Attributes

{{< CFEngine_include_markdown(common-attributes.include.markdown) >}}

### and

**Description:** Combine class sources with AND

The class on the left-hand side is set if all of the class expressions listed
on the right-hand side are true.

**Type:** `clist`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3 {skip TODO}
classes:

  "compound_class" and => { classmatch("host[0-9].*"), "Monday", "Hr02" };
```

**Notes:**

If an expression contains a mixture of different object types that need to be
ANDed together, this list form is more convenient than providing an
expression.

### cancel

**Description:** true/false undefine the promiser class

Undefine the promiser class. This is the inverse of
[`expression`][classes#expression]: where `expression` defines a class, a
promise with `cancel => "true"` removes one that is already defined.

`cancel` is a boolean and carries no condition of its own — guard the promise
with a normal class context to control _when_ the class is undefined.

Unlike the class-defining attributes, a `cancel` promise is evaluated **even
when the promiser class is already defined** — that is precisely when it has
work to do. When the promise is reached and `cancel` is true the class is
undefined (and its persistent record, if any, is removed). If `cancel` is
false, or the class is not currently defined, the promise makes no change.
Reserved hard classes (such as `linux` or `cfengine`) cannot be undefined and
are left in place with a warning.

`cancel` is mutually exclusive with the class-defining attributes (`expression`,
`and`, `or`, `not`, `xor`, `dist`, `select_class`) — combining them is an
`Irreconcilable constraints` error — and also with the class-modifier
attributes (`persistence`, `scope`, `timer_policy`), which only affect how a
class is defined and will cause an error as well when combined with `cancel`.

**Type:** [`boolean`][boolean]

**Default value:** false

**Example:**

```cf3 {skip TODO}
classes:

    "service_enabled" expression => "any";

    # Undefine 'service_enabled' when the maintenance window opens
    maintenance_window::

      "service_enabled" cancel => "true";
```

**Notes:**

A class may be defined again later in the same agent execution (for example by
a class-defining promise evaluated in a later pass). `cancel` therefore does not
guarantee that a class stays undefined for the remainder of the run; it
undefines the class at the point the promise is evaluated.

**History:**

- Introduced in CFEngine 3.28.0.

**See also:** [`expression` classes attribute][classes#expression], [`cancel_kept`, `cancel_repaired` and `cancel_notkept` in classes body][Promise types#cancel_kept]

### dist

**Description:** Generate a probabilistic class distribution

Always set one generic class and one additional class, randomly weighted on a
probability distribution.

**Type:** `rlist`

**Allowed input range:** `-9.99999E100,9.99999E100`

**Example:**

```cf3 {skip TODO}
classes:

  "my_dist"

    dist => { "10", "20", "40", "50" };
```

**Notes:**

In the example above the values sum up to `10+20+40+50 = 120`. When generating
the distribution, CFEngine picks a number between `1-120`, and sets the class
`my_dist` as well as one of the following classes:

```
my_dist_10 (10/120 of the time)
my_dist_20 (20/120 of the time)
my_dist_40 (40/120 of the time)
my_dist_50 (50/120 of the time)
```

### expression

**Description:** Evaluate string expression of classes in normal form

Set the class on the left-hand side if the expression on the right-hand side
evaluates to true. With classes, the notion of "true" is not a boolean state,
because classes can never be false. They are not booleans. They can be defined
or undefined, but it's important to understand that a class may be defined
**during** the execution of the agent, so the result of an expression may
change during execution.

Expressions can be:

- class names, with or without a namespace

- the literals `true` (always defined) and `false` (never defined) that allow JSON booleans to be used inside expressions

- the logical _and_ operation, expressed as `a&b` or `a.b`, which is true if both `a` and `b` are true

- the logical _or_ operation, expressed as `a|b`, which is true if either `a` or `b` are true

- the logical _not_ operation, expressed as `!a`, which is true if `a` is not
  true. Note again here that `a` could **become** true during the execution. So
  if you have `"myclass" expression => "!x"` and `x` starts undefined but is
  defined later, you could have both `x` **and** `myclass` defined!

- parenthesis `(whatever)` which operate as expected to prioritize expression evaluation

- the return value of a function that returns a class, such as `fileexists()` `and()` `userexists()` etc.

**Type:** `class`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3 {skip TODO}
classes:

  "class_name" expression => "solaris|(linux.specialclass)";
  "has_toor"   expression => userexists("toor");

  # it's unlikely a machine will become Linux during execution
  # so this is fairly safe
  "not_linux"   expression => "!linux";

  "a_or_b"   expression => "a|b";
  # yes, it's OK to define a class twice, and this is the same outcome
  # with different syntax
  "a_and_b"   expression => "a&b";
  "a_and_b"   expression => "a.b";

  # yes, it's OK to define a class twice, and this is the same outcome
  # with different syntax
  "linux_and_has_toor" expression => and(userexists("toor"), "linux");
  "linux_and_has_toor" and => { userexists("toor"), "linux" };
```

### or

**Description:** Combine class sources with inclusive OR

The class on the left-hand side will be set if any one (or more) of
the class expressions on the right-hand side are true.

**Type:** `clist`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3 {skip TODO}
classes:

    "compound_test"

      or => { classmatch("linux_x86_64_2_6_22.*"), "suse_10_3" };
```

**Notes:**

This is a useful construction for writing expressions that contain functions.

### persistence

**Description:** Make the class persistent to avoid re-evaluation

The value specifies time in minutes.

**Type:** `int`

**Allowed input range:** `0,99999999999`

**Example:**

```cf3
bundle common setclasses
{
  classes:
    "cached_classes"
      or => { "any" },
      persistence => "1";

    "cached_class"
      expression => "any",
      persistence => "1";
}
```

**Notes:**

This feature can be used to avoid recomputing expensive classes calculations
on each invocation. This is useful if a class discovered is essentially
constant or only slowly varying, such as a hostname or alias from a
non-standard naming facility.
Persistent classes are always global and cannot be set to local
by **scope** directive.

For example, to create a conditional inclusion of costly class evaluations,
put them into a separate bundle in a file `classes.cf`.

```cf3
# promises.cf
body common control
{
  persistent_classes::
    bundlesequence => { "test" };

  !persistent_classes::
    bundlesequence => { "setclasses", "test" };

  !persistent_classes::
    inputs => { "classes.cf" };
}

bundle agent test
{
  reports:
    !my_persistent_class::
      "no persistent class";

    my_persistent_class::
      "persistent class defined";
}
```

Then create `classes.cf`

```cf3 {skip TODO}
# classes.cf

bundle common setclasses
{
classes:

  "persistent_classes"            # timer flag
         expression => "any",
        persistence => "480";

  "my_persistent_class"
                or => { ...long list or heavy function... } ,
       persistence => "480";

}
```

**History:** Was introduced in CFEngine 3.3.0

**See also:** [`persistence` classes attribute][classes#persistence], [`persist_time` in classes body][Promise types#persist_time]

### timer_policy

**Description:** Determines whether a persistent class restarts its counter
when rediscovered.

When a [`persistence`][classes#persistence] timer is set, `timer_policy`
controls what happens on later runs while the class is still defined (loaded
from the persistent store):

- `reset` re-evaluates the promise and restarts the timer, so the class keeps
  persisting for as long as the policy keeps running and the expression stays
  true.
- `absolute` preserves the original expiry. While the class is already defined
  the promise is skipped, so the class disappears once the original timer
  elapses, regardless of how often the policy runs.

This is the counterpart of `timer_policy` in the classes body, which has always
defaulted to `reset`.

**Type:** (menu option)

**Allowed input range:** `absolute|reset`

**Default value:** reset

**Example:**

```cf3
bundle common setclasses
{
  classes:
    "cached_class"
      expression => "any",
      persistence => "120",
      timer_policy => "reset";
}
```

**History:**

- Introduced in CFEngine 3.24.5, 3.27.2, and 3.28.0.
- The default is `reset` as of 3.28.0. In 3.24.5 and 3.27.2 (and later patch
  releases in those series) the default is `absolute`, preserving the prior
  behavior.

**See also:** [`persistence` classes attribute][classes#persistence], [`timer_policy` in classes body][Promise types#timer_policy], [`persist_time` in classes body][Promise types#persist_time]

### not

**Description:** Evaluate the negation of string expression in normal form

The class on the left-hand side will be set if the class expression on the
right-hand side evaluates to false.

**Type:** `class`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3 {skip TODO}
classes:

   "others"  not => "linux|solaris";
   "no_toor" not => userexists("toor");
```

**Notes:**

Knowing that something is not the case is not the same as not knowing whether
something is the case. That a class is not set could mean either. See the note
on [Negative knowledge][classes and decisions].

### scope

**Description:** Scope of the class set by this promise.

**Type:** (menu option)

**Allowed input range:**

```
namespace
bundle
```

**Default value:** `bundle` in agent bundles, `namespace` in common bundles

**Example:**

```cf3 {skip TODO}
classes:
  "namespace_context"
      scope => "namespace";

  "bundle_or_namespace_context"; # without an explicit scope, depends on bundle type

  "bundle_context"
      scope => "bundle";
```

**See also:** [`scope` in `body classes`][Promise types#scope]

### select_class

**Description:** Select one of the named list of classes to define based on
host's fully qualified domain name, the primary IP address and the UID that
cf-agent is running under.

This feature is useful for decentralized dynamic grouping. The class is chosen
deterministically (not randomly) but it is not possible to say which host will
end up in which class in advance. Only that given stable input a host will
always end up in the same class every time while running a given version of
CFEngine.

**Type:** `clist`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3
bundle common g
{
  classes:
    "selection" select_class => { "one", "two" };

  reports:
    one::
      "One was selected";

    two::
      "Two was selected";

    selection::
      "A selection was made";
}
```

**Notes:**

This feature is similar to the [`splayclass` function][splayclass]. However,
instead of selecting a class for a moment in time, it always chooses one class
in the list; the same class each time for a given host. This allows hosts to
be distributed across a controlled list of classes (e.g for load balancing
purposes).

If a list is used as the input to select_class the promise will only actuate if
the list is expandable. If the list has not yet been evaluated, the
select_class will be skipped and wait for a subsequent evaluation pass.

Given stable input, the output of this function will not change between executions of the same version of CFEngine. Its output should not change between versions of CFEngine within the same minor release (3.12.0 -> 3.12.1). Its output may change between minor versions (3.12.0 -> 3.13.0).

### xor

**Description:** Combine class sources with XOR

The class on the left-hand side is set if an odd number of class expressions
on the right-hand side matches. This is most commonly used with two class
expressions.

**Type:** `clist`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3 {skip TODO}
classes:

"order_lunch" xor => { "Friday", "Hr11"}; # we get pizza every Friday
```

### none

**Description:** Check that none of the given classes are defined

The class on the left-hand side is set if none of the class expressions listed
on the right-hand side are true.

**Type:** `clist`

**Allowed input range:** `[a-zA-Z0-9_!@@$|.()\[\]{}:]+`

**Example:**

```cf3 {skip TODO}
classes:

  "all_false" none => { classmatch("Not_defined_[0-9].*"), "Noneday", "Hr42" };
```

**See also:** `none()`

**History:** Introduced in CFEngine 3.30.0
