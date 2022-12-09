
<a name='T-AzFunc4DevOps-AzureDevOps-BuildClientAttribute'></a>
## BuildClientAttribute `type`

Injects BuildHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildDefinitionAttribute'></a>
## BuildDefinitionAttribute `type`

Binds to a [BuildDefinitionProxy](#T-AzFunc4DevOps-AzureDevOps-BuildDefinitionProxy 'AzFunc4DevOps.AzureDevOps.BuildDefinitionProxy') by its ID.
Input only.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildDefinitionAttribute-Id'></a>
### Id `property`

Build Definition ID (an integer number) to bind to.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildDefinitionProxy'></a>
## BuildDefinitionProxy `type`

Represents a BuildDefinition instance.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildProxy'></a>
## BuildProxy `type`

Represents the Build object.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute'></a>
## BuildStatusChangedTriggerAttribute `type`

Triggers a Function when a Build status is changed.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-AgentPoolIds'></a>
### AgentPoolIds `property`

Comma-separated list of Agent Pool IDs.
When specified, only Builds running in those Agent Pools will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-BuildDefinitionIds'></a>
### BuildDefinitionIds `property`

Comma-separated list of Build Definition IDs.
When specified, only Builds from those Build Definitions will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-BuildNumber'></a>
### BuildNumber `property`

When specified, only builds with that particular Build Number will be observed.
E.g. "20221102.5".

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-BuildReasons'></a>
### BuildReasons `property`

Comma-separated list of reasons for build to be triggered.
When specified, only builds caused by those reasons will be observed.
E.g. "Manual,PullRequest,Schedule".

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

When specified, the Function will only be triggered when Build Status changes FROM this value.
E.g. "NotStarted".

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-RepositoryId'></a>
### RepositoryId `property`

When specified, only builds from that repository will be observed.
E.g. "14BAE3DC-067A-4A07-8BA9-1223646C9F44".
TODO: needs to be used together with RepositoryType, so doesn't work yet. Replace with RepositoryName.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-RequestedFor'></a>
### RequestedFor `property`

When specified, only builds triggered by that particular person will be observed.
E.g. "john@doe.com".

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

When specified, the Function will only be triggered when Build Status changes TO this value.
List of allowed values: .
E.g. "Completed".

<a name='T-AzFunc4DevOps-AzureDevOps-GitClientAttribute'></a>
## GitClientAttribute `type`

Injects GitHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-ProjectAttribute'></a>
## ProjectAttribute `type`

Binds to a [ProjectProxy](#T-AzFunc4DevOps-AzureDevOps-ProjectProxy 'AzFunc4DevOps.AzureDevOps.ProjectProxy') by its name.
Input only.

<a name='T-AzFunc4DevOps-AzureDevOps-ProjectClientAttribute'></a>
## ProjectClientAttribute `type`

Injects ProjectHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-ProjectProxy'></a>
## ProjectProxy `type`

Represents the TeamProject object.

<a name='T-AzFunc4DevOps-AzureDevOps-PullRequestProxy'></a>
## PullRequestProxy `type`

Represents the GitPullRequest object.

<a name='T-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute'></a>
## PullRequestStatusChangedTriggerAttribute `type`

Triggered when a Pull Request changes its Status.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

When specified, the Function will only be triggered when Pull Request Status changes FROM this value.
Allowed values: [PullRequestStatusEnum](#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusEnum 'AzFunc4DevOps.AzureDevOps.PullRequestStatusEnum').
E.g. "Draft".

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-Repository'></a>
### Repository `property`

When specified, only Pull Requests in this Repository will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-SourceBranch'></a>
### SourceBranch `property`

When specified, only Pull Requests from this Source Branch will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-TargetBranch'></a>
### TargetBranch `property`

When specified, only Pull Requests into this Target Branch will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

When specified, the Function will only be triggered when Pull Request Status changes TO this value.
Allowed values: [PullRequestStatusEnum](#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusEnum 'AzFunc4DevOps.AzureDevOps.PullRequestStatusEnum').
E.g. "Completed".

<a name='T-AzFunc4DevOps-AzureDevOps-PullRequestStatusEnum'></a>
## PullRequestStatusEnum `type`

Possible Pull Request statuses.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseClientAttribute'></a>
## ReleaseClientAttribute `type`

Injects ReleaseHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute'></a>
## ReleaseCreatedTriggerAttribute `type`

Triggered when a new Release is created.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute-CreatedBy'></a>
### CreatedBy `property`

When specified, only Releases triggered by this user will be observed.
E.g. "john@doe.com".


<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute-ReleaseDefinitionId'></a>
### ReleaseDefinitionId `property`

When specified, only Releases from this Release Definition will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute-ReleaseFolderPath'></a>
### ReleaseFolderPath `property`

When specified, only Releases from this folder will be observed.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentAttribute'></a>
## ReleaseEnvironmentAttribute `type`

Output-only binding for [ReleaseEnvironmentProxy](#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentProxy') object.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy'></a>
## ReleaseEnvironmentProxy `type`

Represents the [ReleaseEnvironment](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-ReleaseEnvironment 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.ReleaseEnvironment') (aka Release Stage) object

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy-AllEnvironments'></a>
### AllEnvironments `property`

References to all other Environments (Stages) of this Release.
Navigate to them by their name.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy-ReleaseProxy'></a>
### ReleaseProxy `property`

Reference to parent Release

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy-ResultValues'></a>
### ResultValues `property`

Result Values of this Release Environment (Stage).
To output a result value, create a shell (bash, cmd, etc.) task, that has "AzFunc4DevOps" in its name
and prints "<AzFunc4DevOps.MyResult>my-value</AzFunc4DevOps.MyResult>" to stdout.
Then "MyResult"="my-value" will appear in this map.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatus'></a>
## ReleaseEnvironmentStatus `type`

When returned from a Function, changes the state of given Release Environment (aka Release Stage)

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatus-ReleaseEnvironmentId'></a>
### ReleaseEnvironmentId `property`

ID of this Release Environment (Stage)

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatus-ReleaseId'></a>
### ReleaseId `property`

ID of the Release this Environment (Stage) belongs to.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusAttribute'></a>
## ReleaseEnvironmentStatusAttribute `type`

Output-only binding for [](#!-ReleaseEnvironmentStatusProxy 'ReleaseEnvironmentStatusProxy') object.
Used mostly for triggering Release Environments (Stages) and setting their Variables.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute'></a>
## ReleaseEnvironmentStatusChangedTriggerAttribute `type`

Triggered when a Release Environment (Stage) changes its Status.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-CreatedBy'></a>
### CreatedBy `property`

When specified, only Releases created by this user will be observed.
E.g. "john@doe.com".


<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

When specified, the Function will only be triggered when Release Environment Status changes FROM this value.
Allowed values: [EnvironmentStatus](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-EnvironmentStatus 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.EnvironmentStatus').
E.g. "NotStarted".

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseDefinitionId'></a>
### ReleaseDefinitionId `property`

When specified, only Releases from this Release Definition will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseEnvironmentId'></a>
### ReleaseEnvironmentId `property`

When specified, only this particular Release Environment (Stage) will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseEnvironmentName'></a>
### ReleaseEnvironmentName `property`

When specified, only Release Environments (Stages) with this particular name will be observed.
E.g. "Stage 1".

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseFolderPath'></a>
### ReleaseFolderPath `property`

When specified, only Releases from this Folder will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

When specified, the Function will only be triggered when Release Environment Status changes TO this value.
Allowed values: [EnvironmentStatus](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-EnvironmentStatus 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.EnvironmentStatus').
E.g. "Succeeded".

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseProxy'></a>
## ReleaseProxy `type`

Represents the [Release](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-Release 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.Release') object

<a name='T-AzFunc4DevOps-AzureDevOps-TestAttachmentProxy'></a>
## TestAttachmentProxy `type`

Represents a Test Case Step File Attachment

<a name='T-AzFunc4DevOps-AzureDevOps-TestCaseAttribute'></a>
## TestCaseAttribute `type`

Binds to a [TestCaseProxy](#T-AzFunc4DevOps-AzureDevOps-TestCaseProxy 'AzFunc4DevOps.AzureDevOps.TestCaseProxy') (a Work Item with Type = "Test Case").
Input/Output.

<a name='T-AzFunc4DevOps-AzureDevOps-TestCaseId'></a>
## TestCaseId `type`

Combines Test Case ID and a list of Test Configuration Ids ('Windows', 'Linux' etc.) assigned to it.

<a name='P-AzFunc4DevOps-AzureDevOps-TestCaseId-ConfigurationIds'></a>
### ConfigurationIds `property`

(Optional) IDs of Test Configurations assigned to this Test Case.

<a name='P-AzFunc4DevOps-AzureDevOps-TestCaseId-Id'></a>
### Id `property`

Work Item ID of this Test Case.

<a name='T-AzFunc4DevOps-AzureDevOps-TestCaseProxy'></a>
## TestCaseProxy `type`

Represents the 'Test Case' work item.

<a name='P-AzFunc4DevOps-AzureDevOps-TestCaseProxy-TestSteps'></a>
### TestSteps `property`

List of Steps in this Test Case

<a name='T-AzFunc4DevOps-AzureDevOps-TestPlanClientAttribute'></a>
## TestPlanClientAttribute `type`

Injects TestPlanHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-TestStepProxy'></a>
## TestStepProxy `type`

Represents a Test Case Step

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Attachments'></a>
### Attachments `property`

List of attachments (screenshots, images, documents etc.), that belong to this Test Step.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Description'></a>
### Description `property`

Arbitrary description.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-ExpectedResult'></a>
### ExpectedResult `property`

Expected result of this step.
E.g. "Browser windows opens".

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Id'></a>
### Id `property`

ID of this Test Step.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-SharedStepId'></a>
### SharedStepId `property`

If this is a shared step, here comes its ID.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-TestStepType'></a>
### TestStepType `property`

Test Step Type. 
Allowed values: [TestStepType](#T-Microsoft-TeamFoundation-TestManagement-WebApi-TestStepType 'Microsoft.TeamFoundation.TestManagement.WebApi.TestStepType')

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Title'></a>
### Title `property`

Action text.
E.g. "Open browser window".

<a name='T-AzFunc4DevOps-AzureDevOps-TestPlanAttribute'></a>
## TestPlanAttribute `type`

Binds to a [TestPlanProxy](#T-AzFunc4DevOps-AzureDevOps-TestPlanProxy 'AzFunc4DevOps.AzureDevOps.TestPlanProxy') (a collection of Test Cases).
Input/Output.

<a name='P-AzFunc4DevOps-AzureDevOps-TestPlanAttribute-Id'></a>
### Id `property`

ID of Test Plan to bind to. Integer number.
Required.

<a name='T-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute'></a>
## TestSuiteAttribute `type`

Binds to a [TestSuiteProxy](#T-AzFunc4DevOps-AzureDevOps-TestSuiteProxy 'AzFunc4DevOps.AzureDevOps.TestSuiteProxy') (a collection of Test Cases).
Input/Output.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute-Id'></a>
### Id `property`

(Optional) ID of a particular Test Suite.
If not specified, binds to parent Test Plan's Root (aka default) Test Suite.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute-PlanId'></a>
### PlanId `property`

ID of parent Test Plan. Integer number.
Required.


<a name='T-AzFunc4DevOps-AzureDevOps-TestPlanProxy'></a>
## TestPlanProxy `type`

Represents the 'Test Plan' object.

<a name='P-AzFunc4DevOps-AzureDevOps-TestPlanProxy-OriginalJson'></a>
### OriginalJson `property`

Snapshot of this object, in JSON form. Used for change detection.


<a name='T-AzFunc4DevOps-AzureDevOps-TestSuiteProxy'></a>
## TestSuiteProxy `type`

Represents the 'Test Suite' object.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteProxy-OriginalJson'></a>
### OriginalJson `property`

Snapshot of this object, in JSON form. Used for change detection.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteProxy-TestCases'></a>
### TestCases `property`

List of Test Cases in this Test Suite.

<a name='T-AzFunc4DevOps-AzureDevOps-VssConnectionAttribute'></a>
## VssConnectionAttribute `type`

Injects VssConnection instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkClientAttribute'></a>
## WorkClientAttribute `type`

Injects WorkHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemAttribute'></a>
## WorkItemAttribute `type`

Binds to a [WorkItemProxy](#T-AzFunc4DevOps-AzureDevOps-WorkItemProxy 'AzFunc4DevOps.AzureDevOps.WorkItemProxy') (a generic Work Item instance).
Input/Output.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemAttribute-Id'></a>
### Id `property`

ID of a Work Item to bind to. Should only be used for Input bindings.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemChange'></a>
## WorkItemChange `type`

Represents a change in a Work Item. Used as a Function's parameter type for [WorkItemChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute').

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChange-NewVersion'></a>
### NewVersion `property`

The new state of a Work Item.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChange-OldVersion'></a>
### OldVersion `property`

The previous state of a Work Item.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute'></a>
## WorkItemChangedTriggerAttribute `type`

Triggers a Function when a Work Item is changed. Changes are detected by watching Work Item's revision numbers.
Function's parameter should be of [WorkItemChange](#T-AzFunc4DevOps-AzureDevOps-WorkItemChange 'AzFunc4DevOps.AzureDevOps.WorkItemChange') type.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.
Use [WiqlQueryWhereClause](#P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-WiqlQueryWhereClause 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute.WiqlQueryWhereClause') property to restrict the kind of Work Items to be triggered for.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FieldName'></a>
### FieldName `property`

Name of specific Field to watch for changes in.
E.g. "System.Title".
When specified, the Function will only be triggered when that Field's value changes.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

Should be used together with [FieldName](#P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FieldName 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute.FieldName').
When specified, the Function will only be triggered when that Field's value changes FROM this value to some other value.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

Should be used together with [FieldName](#P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FieldName 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute.FieldName').
When specified, the Function will only be triggered when that Field's value changes TO this value.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-WiqlQueryWhereClause'></a>
### WiqlQueryWhereClause `property`

WIQL WHERE filter.
E.g. "[Work Item Type] = 'User Story'".
When specified, the Function will only be triggered for items, that satisfy that filter.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemClientAttribute'></a>
## WorkItemClientAttribute `type`

Injects WorkHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute'></a>
## WorkItemCreatedTriggerAttribute `type`

Triggered when a new Work Item is created.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.
Use [WiqlQueryWhereClause](#P-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute-WiqlQueryWhereClause 'AzFunc4DevOps.AzureDevOps.WorkItemCreatedTriggerAttribute.WiqlQueryWhereClause') property to restrict the kind of Work Items to be triggered for.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute-WiqlQueryWhereClause'></a>
### WiqlQueryWhereClause `property`

WIQL WHERE filter.
E.g. "[Work Item Type] = 'User Story'".
When specified, the Function will only be triggered for items, that satisfy that filter.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemProxy'></a>
## WorkItemProxy `type`

Represents a generic Work Item.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-AreaId'></a>
### AreaId `property`

System.AreaId field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-AreaPath'></a>
### AreaPath `property`

System.AreaPath field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-AuthorizedDate'></a>
### AuthorizedDate `property`

System.AuthorizedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-ChangedBy'></a>
### ChangedBy `property`

System.ChangedBy field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-ChangedDate'></a>
### ChangedDate `property`

System.ChangedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-CompletedWork'></a>
### CompletedWork `property`

Microsoft.VSTS.Scheduling.CompletedWork field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-CreatedBy'></a>
### CreatedBy `property`

System.CreatedBy field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-CreatedDate'></a>
### CreatedDate `property`

System.CreatedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Description'></a>
### Description `property`

System.Description field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Effort'></a>
### Effort `property`

Microsoft.VSTS.Scheduling.Effort field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-IterationId'></a>
### IterationId `property`

System.IterationId field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-IterationPath'></a>
### IterationPath `property`

System.IterationPath field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-OriginalEstimate'></a>
### OriginalEstimate `property`

Microsoft.VSTS.Scheduling.OriginalEstimate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-OriginalJson'></a>
### OriginalJson `property`

Snapshot of this object, in JSON form. Used for change detection.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Parent'></a>
### Parent `property`

System.Parent field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Priority'></a>
### Priority `property`

Microsoft.VSTS.Common.Priority field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Reason'></a>
### Reason `property`

System.Reason field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-RemainingWork'></a>
### RemainingWork `property`

Microsoft.VSTS.Scheduling.RemainingWork field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-RevisedDate'></a>
### RevisedDate `property`

System.RevisedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Severity'></a>
### Severity `property`

Microsoft.VSTS.Common.Severity field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-State'></a>
### State `property`

System.State field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-TeamProject'></a>
### TeamProject `property`

System.TeamProject field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Title'></a>
### Title `property`

System.Title field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-WorkItemType'></a>
### WorkItemType `property`

System.WorkItemType field.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute'></a>
## WorkItemsAttribute `type`

Binds to an IEnumerable of WorkItemProxy.
Use [WiqlQueryWhereClause](#P-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute-WiqlQueryWhereClause 'AzFunc4DevOps.AzureDevOps.WorkItemsAttribute.WiqlQueryWhereClause') property to specify a WIQL query for items to be returned.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute-WiqlQueryWhereClause'></a>
### WiqlQueryWhereClause `property`

WIQL WHERE filter for Work Items to be returned.
E.g. "[Work Item Type] = 'User Story'".
