You can create custom Objective classes by inheriting from `Objective`.
Make sure you got the StoryFramework.dll as a Reference.

There are 6 main overridable methods, nothing else should be tempered with except you know exactly what you are doing.

You can override three methods for events that should happen on either condition of an objective.
```cs
//Fires once when objective starts
public virtual void OnStart() { }
//Fires once when objective finishes
public virtual void OnFinish() { }
//Fires once when objective fails
public virtual void OnFail() { }
```

Furthermore you can override the main states of the objective.
```cs
//This defines whether or not the objective is active and working
public virtual bool Active => base.Active;
//If this is true, the objective will be finished
public virtual bool ObjectiveComplete => base.ObjectiveComplete;
//If this is true, the objective will be failed
public virtual bool ObjectiveFailed => base.ObjectiveFailed;