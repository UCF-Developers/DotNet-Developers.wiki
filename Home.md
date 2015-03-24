Welcome to the DotNet Developers wiki!

Use this repository to document code that may be useful to other developers within UCF.

<https://github.com/UCF-Developers/DotNet-Developers/wiki/tesst>

[tesst](https://github.com/UCF-Developers/DotNet-Developers/wiki/tesst)

[[invalid link]]

```c#
private readonly IAuditEventLogger auditEventLogger;
private readonly IRepository<MigrationData> migrationDataRep;

public MigrationDataController(IAuditEventLogger auditEventLogger, IRepository<MigrationData> migrationDataRep)
{
    this.auditEventLogger = auditEventLogger;
    this.migrationDataRep = migrationDataRep;
}

[HttpGet]
public ActionResult Index(int? migrationGroupId)
{
    MigrationDataViewModel model = new MigrationDataViewModel();
    model.MigrationGroupId = migrationGroupId;
    return View(model);
}
```