# DIS Culling Mode

Determines what all DIS info should be culled. Allows for updates to happen less frequently for entities that aren't currently important.

```c#
public enum EDISCullingMode
{
	None,
	CullDeadReckoning,
	CullAll
};
```

---

## Values

|Name|Description|
|---:|---|
|None|Don't cull any DIS updates.|
|CullDeadReckoning|Cull only dead reckoning updates.|
|CullAll|Cull all DIS updates. Currently only performs dead reckoning culling.|

---
