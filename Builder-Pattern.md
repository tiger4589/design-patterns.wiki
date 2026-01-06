# Introduction

We have previously discussed one of the different software design patterns: the [Decorator Pattern](https://allphi.eu/en/blog/decorator-pattern).
Today we're going to dive into another pattern, one of the creational ones, called the _Builder pattern_.


# What is a Builder Design Pattern?

The builder is a creational design pattern that simplify constructing a complex object while allowing you to produce different types and representations of an object using the same code by separating the construction of that complex object and its representation.

# Analogy

As usual, before we dive into technical details, let's see how we can relate to the builder pattern in our daily life.

Imagine you'd like to order a new PC, and you're only looking for specific components to customize, and you don't care about the rest.
When you decide to order you're surprised that you have to specify all and each component inside your PC, even some stuff that you don't know or care about.

A better approach would be to have a kind of a default settings that you could change. For example, instead of specifying all the components, you get them all filled in by default, based on the type of PC you'd like to build, and then you choose what to change if any.

This is exactly what the builder pattern could help with in software development.

# Concept

The simplest way to define the structure of the builder pattern is the following:

<img width="451" height="276" alt="builder" src="https://github.com/user-attachments/assets/16bfb1f7-4fac-4abc-a097-dfbb4a2adb16" />

A more complete way (which is optional in my opinion) is the following:

<img width="486" height="143" alt="builder-full" src="https://github.com/user-attachments/assets/68157037-2524-4354-ad20-4f74ec439488" />

* The `IBuilder` interface declares constructions steps common to all types.
* Concrete builders are different implementations with different construction steps and different default values.
* The `Director` defines an order to call in construction steps, to allow the reuse of specific configurations.

# Simple example using the builder pattern

Assume we're creating a library that can run Cron jobs based on a Cron expression and some different options.
Let's consider the following options:

* Start Date
* End Date
* Numbers of times to execute
* What to execute
* Cron Expression


Adding all these options into one or even more constructors will immediately make your class very complex, and will end up creating an anti-pattern called telescoping constructors leading to unreadable, hard-to-maintain code with confusing parameter orders.

The builder pattern will help fix this problem and make the code cleaner in this instance.

## Implementation

We won't go in depth about the whole Cron scheduler, and we'll only focus on how to create the options.
We'll first start with the options class:

```csharp
public class SchedulerOptions(string cronExpression)
{
    public string CronExpression { get; } = cronExpression;
    public DateTime StartDate { get; set; } = DateTime.Now;
    public DateTime EndDate { get; set; } = DateTime.Now.AddYears(1);
    public Action? ActionToExecute { get; set; }
    public int? NumberOfTimesToExecute { get; set; }
}
```

Consider that our job scheduler will need these options to run. In order to facilitate the creation of these options, we'll provide our clients with an Options Builder to easily create a different instance for each job, such as the following:

```csharp
public class SchedulerOptionsBuilder(string cronExpression)
{
    private readonly SchedulerOptions _options = new(cronExpression);

    public SchedulerOptions Build() => _options;

    public SchedulerOptionsBuilder WithStartDate(DateTime startDate)
    {
        _options.StartDate = startDate;
        return this;
    }

    public SchedulerOptionsBuilder WithEndDate(DateTime endDate)
    {
        _options.EndDate = endDate;
        return this;
    }

    public SchedulerOptionsBuilder WithStartAndEndDate(DateTime startDate, DateTime endDate)
    {
        _options.StartDate = startDate;
        _options.EndDate = endDate;
        return this;
    }

    public SchedulerOptionsBuilder WithActionToExecute(Action action)
    {
        _options.ActionToExecute = action;
        return this;
    }

    public SchedulerOptionsBuilder WithNumberOfTimesToExecute(int numberOfTimes)
    {
        _options.NumberOfTimesToExecute = numberOfTimes;
        return this;
    }
}
```

You can see the different construction steps that we have added to our builder:

* WithStartDate
* WithEndDate
* WithStartAndEndDate
* WithActionToExecute
* WithNumberOfTimesToExecute

They all return the instance of the builder you're using to allow the client to chain more than one step at a time, for example:

```csharp

var options = new SchedulerOptionsBuilder()
                  .WithNumberOfTimesToExecute(5)
                  .WithActionToExecute(action)
                  .WithStartDate(startDate)
                  .Build();
```

Not using any of the construction steps is also doable, and will return the default options without any customizations.

This is a much cleaner way to build your options, and it helps your clients in understanding what they're dealing with in a much more meaningful way.

# Final Thoughts

## Advantages

* Gets rid of telescoping constructors
* Readable and fluent client code.
* Can be extended easily.
* Helps in achieving the following principles: Single Responsibility, Open Closed.

## Disadvantages

* It will create more code, but it's usually not considered a big deal in this case.

***

There you have it! How to implement a simple builder pattern!
The demo code can be found [here](https://github.com/tiger4589/design-patterns/tree/main/CreationalPatterns/BuilderPattern/Builder.Example), and if you're interested in the Cron Scheduler, the full code can be found [here](https://github.com/tiger4589/CronScheduler)










