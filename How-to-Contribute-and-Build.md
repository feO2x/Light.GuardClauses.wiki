You thought of an assertion that you'd like to add to **Light.GuardClauses**? That's awesome! Here is how you can add your ideas to the project:

1. **Create an issue**: before doing anything else, please create an issue where you describe what you have in mind. This way you and I can discuss and coordinate the implementation of your idea.
2. **Get the source code**: fork and clone the repository. Get accustomed to the way **Light.GuardClauses** is structured and how the functional and performance tests are written. Please use the same style guide as the rest of source code.
3. **Create a branch for each feature**: besides the actual implementation, each feature should be tested functionally (in the Light.GuardClauses.Tests project) and performance-wise (in the Light.GuardClauses.Performance project).
4. **Send me a pull request for each feature**: please keep your pull requests as small as possible. Don't put two or more features in the same pull request. I think small pull requests take considerably less time to evaluate.

And that's it - I hope to see a lot of feedback and PRs from you! Let's get into the nitty-gritty details of setting your machine up.

## Building the source code

### Visual Studio and MSBuild

Light.GuardClauses uses the MSBuild 15 csproj format that allows [multi-targeting different framework versions](https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-multitargeting-overview). Thus you should have a version of Visual Studio or MSBuild that supports this "new" csproj format (15.6 or later). Personally, I encourage you to use the latest RTM version of VS / MSBuild as this is normally the one that I use myself.

### Overview of the different projects

The source code contains two solution (sln) files that hold a different amount of projects: Light.GuardClauses.sln only contains the production code (Light.GuardClauses.csproj) as well as the functional test project (Light.GuardClauses.Tests.csproj). The second solution Light.GuardClauses.AllProjects contains four additional projects: the performance test project (Light.GuardClauses.Performance.csproj), two analyzer projects that are used to check XML comments, as well as a small unit test project specifically for .NET 3.5 Compact Framework.

Here is a small listing of the different projects:
- **Light.GuardClauses**: contains the actual production code. Is built against the following frameworks: `netstandard2.0;netstandard1.0;net45;net40;sl5;net35;net35-cf`
- **Light.GuardClauses.Tests**: contains the functional tests for the production code. Based on [xUnit.net](https://xunit.github.io/) and [FluentAssertions](https://fluentassertions.com/). Is built against the following frameworks: `netcoreapp2.1;netcoreapp1.1;net47`
- **Light.GuardClauses.Performance**: contains performance tests using [Benchmark.NET](https://github.com/dotnet/BenchmarkDotNet). Built against `netcoreapp2.1;net47`.
- **Light.GuardClauses.Tests.Net35CompactFramework**: contains functional tests especially for the .NET 3.5 Compact Framework. Based on Nunit3 CF. Built against `net35-cf`.
- **Light.GuardClauses.InternalRoslynAnalyzers**: contains analyzers that check if some of the XML comments are always structured in the same way. Built against `netstandard2.0`.
- **Light.GuardClauses.InternalRoslynAnalyzers.Tests**: contains functional tests for the analyzers. Built against `netcoreapp2.1`.  

### Changing the TargetFrameworks for your local development machine

Light.GuardClauses supports a wide range of .NET framework versions. Some of these might not be present on your local development machine (especially the more exotic ones like old .NET versions or Silverlight 5). You can customize which target frameworks should be used for the Light.GuardClauses.csproj and Light.GuardClauses.Tests.csproj projects.

To achive that, create a text file named TargetFrameworks.props that resides alongside the corresponding csproj file, just like this:

![Example of TargetFramework.props](https://raw.githubusercontent.com/feO2x/Light.GuardClauses/master/Images/TargetFrameworksProps.PNG)

In this file, you can specify which TargetFrameworks should be used like this:

```xml
<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <PropertyGroup>
      <TargetFrameworks>netstandard2.0;net45</TargetFrameworks>
  </PropertyGroup>
</Project>
```

**Be careful:** Light.GuardClauses only supports the mentioned frameworks in the list above. If you use any other target framework that is not listed, there is no guarantee that the source code will compile.

## An example of a typical assertion

You wonder what a typical assertion looks like? Let's take a look at the actual implementation of `MustNotBeNullOrEmpty` for strings to give you an idea:

```csharp
        /// <summary>
        /// Ensures that the specified string is not null or empty, or otherwise throws an <see cref="ArgumentNullException" /> or <see cref="EmptyStringException" />.
        /// </summary>
        /// <param name="parameter">The string to be checked.</param>
        /// <param name="parameterName">The name of the parameter (optional).</param>
        /// <param name="message">The message that will be passed to the resulting exception (optional).</param>
        /// <exception cref="EmptyStringException">Thrown when <paramref name="parameter" /> is an empty string.</exception>
        /// <exception cref="ArgumentNullException">Thrown when <paramref name="parameter" /> is null.</exception>
#if (NETSTANDARD2_0 || NETSTANDARD1_0 || NET45 || SILVERLIGHT)
        [MethodImpl(MethodImplOptions.AggressiveInlining)]
#endif
        [ContractAnnotation("parameter:null => halt; parameter:notnull => notnull")]
        public static string MustNotBeNullOrEmpty(this string parameter, string parameterName = null, string message = null)
        {
            if (parameter == null)
                Throw.ArgumentNull(parameterName, message);
            if (parameter.Length == 0)
                Throw.EmptyString(parameterName, message);

            return parameter;
        }

        /// <summary>
        /// Ensures that the specified string is not null or empty, or otherwise throws your custom exception.
        /// </summary>
        /// <param name="parameter">The string to be checked.</param>
        /// <param name="exceptionFactory">The delegate that creates your custom exception. <paramref name="parameter" /> is passed to this delegate.</param>
        /// <exception cref="Exception">Your custom exception thrown when <paramref name="parameter" /> is an empty string or null.</exception>
#if (NETSTANDARD2_0 || NETSTANDARD1_0 || NET45 || SILVERLIGHT)
        [MethodImpl(MethodImplOptions.AggressiveInlining)]
#endif
        [ContractAnnotation("parameter:null => halt; parameter:notnull => notnull; exceptionFactory:null => halt")]
        public static string MustNotBeNullOrEmpty(this string parameter, Func<string, Exception> exceptionFactory)
        {
            if (string.IsNullOrEmpty(parameter))
                Throw.CustomException(exceptionFactory, parameter);
            return parameter;
        }
```

When you want to add your own assertions, please keep the following things in mind:

- Every assertion that throws exceptions (these begin with `Must...`) usually has two overloads: one that takes an optional `parameterName` and `message` and one that takes an `exceptionFactory` to throw a custom exception.
- Do not throw exceptions within the assertion, use the `Throw` class instead. This is done for performance reasons as methods that only contain a throw statement are handled differently by the runtime (they are treated as cold paths by default which increases CPU instruction throughput, reducing the need to load code from different pages). **Important: measure** (i.e. write a performance benchmark for your new assertion)!
- Most of the assertions only check one thing, but the example above actually checks two things: the string being null and the string being empty. When implementing your assertions, keep the following things in mind (as every assertion of Light.GuardClauses works this way):
  - Always pass the `parameterName` and `message` to the resulting exception when the user specified it.
  - Always throw the custom exception, no matter which check fails inside an assertion.
- When designing a new assertion, check if it would be useful to introduce a new exception class to the `Light.GuardClauses.Exceptions` namespace (like the `EmptyStringException` in the example above). The name of these exceptions should immediately point the end-user to the problem. Also, these exceptions usually derive from `ArgumentException` (directly or indirectly) as the main purpose of Light.GuardClauses is to validate parameters. Please ensure that this exception can be serialized in the frameworks that support this functionality.
- When your assertion is not containing too many statements, please apply `MethodImplOptions.AggressiveInlining`. This is done for performance reasons as the JIT will usually inline the statements in the calling method which avoids the method call overhead. **Again, measure!**
- Where possible, tell R# how the return value looks like using [Contract Annotations](https://www.jetbrains.com/help/resharper/Contract_Annotations.html).
- Provide XML comments for your assertion
- Provide automated test that check every code path through the assertion.
- Provide a benchmark that checks the performance of your new assertion.