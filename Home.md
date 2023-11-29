# Welcome to the Tafs.Activities wiki!

The Tafs.Activities library strives to provide a set of common tools and types for Windows Workflow Foundation. Many libraries multitarget for both NetFx and .NET 6 and newer to provide compatibility across multiple versions of Workflow Foundation. This is primarily designed for consumption by those using UiPath, but anyone using any implementations of [CoreWF](https://github.com/UiPath/CoreWF) or tooling powered by it may find these libraries useful.

Many types are code-first, and do not have a reliance on CoreWF. These types may be consumed by a wide variety of projects.

## Available Libraries

- Tafs.Activities.ActivityBase - Provides an alternative design for AsyncTaskCodeActivity types.

- Tafs.Activities.Commons - Provides some helpful, though non-specific types and extensions.

- Tafs.Activities.Extensions - Provides some helpful CodeActivities, generally to help eliminate some pain points with WorkflowFoundation.
- Tafs.Activities.Extensions.Design - Provides the design types for Tafs.Activities.Extensions. **This library requires Windows.**

- Tafs.Activities.Finance - Provides some helpful types for working with finance. Currently the only type is [SocialSecurityNumber](https://github.com/TA-RPA/Tafs.Activities/blob/main/src/Tafs.Activities.Finance/Models/SocialSecurityNumber.cs), but more types may come soon.

- Tafs.Activities.Functions - Maps a lambda statement to a Func<T>.

- Tafs.Activities.NetworkActivities - Provides a set of activities for interacting with web APIs. **Obsolete**

- Tafs.Activities.Results.Extensions - Provides a set of Remora.Results ResultErrors for RPA applications.

- Tafs.Activities.SecureStringConverter - Provides an activity and helper method for converting SecureString to and from a string.

- Tafs.Activities.TafsAPI - Provides network types for interfacing with the TAFS API.
- Tafs.Activities.TafsAPI.Activities - Provides activities for interfacing with the TAFS API from within Workflow Foundation.