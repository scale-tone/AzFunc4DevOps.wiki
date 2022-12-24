# Currently supported triggers and bindings

## Triggers

- [BuildStatusChangedTrigger](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.BuildStatusChangedTriggerAttribute') - triggers a Function when status of a Build changes. Binds to [BuildProxy](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#buildproxy-type) type.

- [PullRequestStatusChangedTrigger](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.PullRequestStatusChangedTriggerAttribute') - triggers a Function when status of a Pull Request changes. Binds to [PullRequestProxy](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#pullrequestproxy-type) type. [Example](https://github.com/scale-tone/AzFunc4DevOps/blob/main/samples/TriggerBuildWhenPullRequestCompleted.cs).

- [ReleaseCreatedTrigger](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseCreatedTriggerAttribute') - triggers a Function when a new Release is triggered. Binds to [ReleaseProxy](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#releaseproxy-type) type.

- [ReleaseEnvironmentStatusChangedTrigger](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentStatusChangedTriggerAttribute') - triggers a Function when status of a Release Environment (aka Release Stage) changes. Binds to [ReleaseEnvironmentProxy](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#releaseenvironmentproxy-type) type. [Example](https://github.com/scale-tone/AzFunc4DevOps/blob/main/samples/PassVariablesBetweenReleaseStages.cs).

- [WorkItemChangedTrigger](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute') - triggers a Function when a Work Item changes. Binds to [WorkItemChange](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#workitemchange-type) type (which gives you the previous and the current versions of the changed Work Item). [Example](https://github.com/scale-tone/AzFunc4DevOps/blob/main/samples/AlignRemainingWorkWithCompletedWork.cs).

- [WorkItemCreatedTrigger](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemCreatedTriggerAttribute') - triggers a Function when a new Work Item is created. Binds to [WorkItemProxy](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#workitemproxy-type) type. [Example](https://github.com/scale-tone/AzFunc4DevOps/blob/main/samples/CreateTestSuiteForBug.cs).

## Bindings

- [BuildClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-BuildClientAttribute 'AzFunc4DevOps.AzureDevOps.BuildClientAttribute') - gives you an instance of [BuildHttpClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.teamfoundation.build.webapi.buildhttpclient).

- [BuildDefinition](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-BuildDefinitionAttribute 'AzFunc4DevOps.AzureDevOps.BuildDefinitionAttribute')

- [GenericProjectBinding](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-GenericProjectBindingAttribute 'AzFunc4DevOps.AzureDevOps.GenericProjectBindingAttribute')

- [GitClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-GitClientAttribute 'AzFunc4DevOps.AzureDevOps.GitClientAttribute') - gives you an instance of [GitHttpClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.teamfoundation.sourcecontrol.webapi.githttpclient).

- [Project](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ProjectAttribute 'AzFunc4DevOps.AzureDevOps.ProjectAttribute')

- [ProjectClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ProjectClientAttribute 'AzFunc4DevOps.AzureDevOps.ProjectClientAttribute') - gives you an instance of [ProjectHttpClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.teamfoundation.core.webapi.projecthttpclient).

- [ReleaseClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ReleaseClientAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseClientAttribute') - gives you an instance of [ReleaseHttpClient](https://www.nuget.org/packages/Microsoft.VisualStudio.Services.Release.Client).

- [ReleaseEnvironment](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentAttribute')

- [ReleaseEnvironmentStatus](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentStatusAttribute')

- [TestCase](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-TestCaseAttribute 'AzFunc4DevOps.AzureDevOps.TestCaseAttribute')

- [TestPlan](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-TestPlanAttribute 'AzFunc4DevOps.AzureDevOps.TestPlanAttribute')

- [TestPlanClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-TestPlanClientAttribute 'AzFunc4DevOps.AzureDevOps.TestPlanClientAttribute') - gives you an instance of [TestPlanHttpClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.visualstudio.services.testmanagement.testplanning.webapi.testplanhttpclient).

- [TestSuite](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute 'AzFunc4DevOps.AzureDevOps.TestSuiteAttribute')

- [VssConnection](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-VssConnectionAttribute 'AzFunc4DevOps.AzureDevOps.VssConnectionAttribute') - gives you an instance of [VssConnection](https://learn.microsoft.com/en-us/previous-versions/visualstudio/visual-studio-2013/dn245455(v=vs.120)).

- [WorkClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-WorkClientAttribute 'AzFunc4DevOps.AzureDevOps.WorkClientAttribute') - gives you an instance of [WorkHttpClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.teamfoundation.work.webapi.workhttpclient).

- [WorkItem](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-WorkItemAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemAttribute')

- [WorkItemClient](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-WorkItemClientAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemClientAttribute') - gives you an instance of [WorkItemTrackingHttpClient](https://learn.microsoft.com/en-us/dotnet/api/microsoft.teamfoundation.workitemtracking.webapi.workitemtrackinghttpclient).

- [WorkItems](https://github.com/scale-tone/AzFunc4DevOps/wiki/Reference#T-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemsAttribute')
