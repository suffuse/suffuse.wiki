This page contains a set of principles and ideas that we deem important. Note that these might change over time.

## Zero effort

Do not introduce anything that requires more than a trivial amount of effort. Everything we require from a user should be rewarded with a 'never seen before' amount of return on investment. The question "How hard can it be to do?" should be rewarded with "Wow, that was easier than I thought."

## Accept the mess we created, provide a way to move forward

We should not fight what already exists, not matter how bad it is. Instead we will work with it, and provide a way to escape the current situation without altering it. This means it will never break again: we will be 100% backwards compatible. We will provide a layer that enables us to gradually improve the computing experience.

## Opt-in

We will not force users to do anything differently. It should be so easy and intuitive to work with, and such an improvement, that users will want to use Suffuse.

## Dog food everything

There are no special privileges for Suffuse other than providing the bindings to the OS and the interface to create Suffuse file systems. For all other 'built-in' features it will use virtual file systems (or API's) itself. This allows users to have the exact same power as core library developers.

## Two groups of users

We make a distinction between two types of users:

- __End users__: users with no 'computer experience'. For them it should be very easy to make their life a tiny bit easier. They should be able to use file systems provided by others and share configurations.
- __Suffuse users__: these users are able to create their own file systems. Their level of experience with computers has a direct relation with the complexity of the file systems they can create. This ranges from configuring a file system using Confuse (no programming required) to packaging a complete file system with multiple file types and transformations.
