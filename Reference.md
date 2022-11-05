
# Contents

## Triggers

- [BuildStatusChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.BuildStatusChangedTriggerAttribute')
- [PullRequestStatusChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.PullRequestStatusChangedTriggerAttribute')
- [PullRequestStatusChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.PullRequestStatusChangedTriggerAttribute')
- [ReleaseCreatedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseCreatedTriggerAttribute')
- [ReleaseEnvironmentStatusChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentStatusChangedTriggerAttribute')
- [WorkItemChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute')
- [WorkItemCreatedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemCreatedTriggerAttribute')

## Bindings

- [BuildClientAttribute](#T-AzFunc4DevOps-AzureDevOps-BuildClientAttribute 'AzFunc4DevOps.AzureDevOps.BuildClientAttribute')
- [BuildDefinitionAttribute](#T-AzFunc4DevOps-AzureDevOps-BuildDefinitionAttribute 'AzFunc4DevOps.AzureDevOps.BuildDefinitionAttribute')
- [GenericProjectBindingAttribute](#T-AzFunc4DevOps-AzureDevOps-GenericProjectBindingAttribute 'AzFunc4DevOps.AzureDevOps.GenericProjectBindingAttribute')
- [GitClientAttribute](#T-AzFunc4DevOps-AzureDevOps-GitClientAttribute 'AzFunc4DevOps.AzureDevOps.GitClientAttribute')
- [ProjectAttribute](#T-AzFunc4DevOps-AzureDevOps-ProjectAttribute 'AzFunc4DevOps.AzureDevOps.ProjectAttribute')
- [ProjectClientAttribute](#T-AzFunc4DevOps-AzureDevOps-ProjectClientAttribute 'AzFunc4DevOps.AzureDevOps.ProjectClientAttribute')
- [ReleaseClientAttribute](#T-AzFunc4DevOps-AzureDevOps-ReleaseClientAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseClientAttribute')
- [ReleaseEnvironmentAttribute](#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentAttribute')
- [ReleaseEnvironmentStatusAttribute](#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusAttribute 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentStatusAttribute')
- [TestCaseAttribute](#T-AzFunc4DevOps-AzureDevOps-TestCaseAttribute 'AzFunc4DevOps.AzureDevOps.TestCaseAttribute')
- [TestPlanClientAttribute](#T-AzFunc4DevOps-AzureDevOps-TestPlanClientAttribute 'AzFunc4DevOps.AzureDevOps.TestPlanClientAttribute')
- [TestSuiteAttribute](#T-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute 'AzFunc4DevOps.AzureDevOps.TestSuiteAttribute')
- [VssConnectionAttribute](#T-AzFunc4DevOps-AzureDevOps-VssConnectionAttribute 'AzFunc4DevOps.AzureDevOps.VssConnectionAttribute')
- [WorkClientAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkClientAttribute 'AzFunc4DevOps.AzureDevOps.WorkClientAttribute')
- [WorkItemAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemAttribute')
- [WorkItemClientAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemClientAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemClientAttribute')
- [WorkItemsAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemsAttribute')


# Reference


<a name='T-AzFunc4DevOps-AzureDevOps-BuildClientAttribute'></a>
## BuildClientAttribute `type`

##### Summary

Injects BuildHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildDefinitionAttribute'></a>
## BuildDefinitionAttribute `type`

##### Summary

Binds to a [BuildDefinitionProxy](#T-AzFunc4DevOps-AzureDevOps-BuildDefinitionProxy 'AzFunc4DevOps.AzureDevOps.BuildDefinitionProxy') by its ID.
Input only.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildDefinitionAttribute-Id'></a>
### Id `property`

##### Summary

Build Definition ID (an integer number) to bind to.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildDefinitionProxy'></a>
## BuildDefinitionProxy `type`

##### Summary

Represents a BuildDefinition instance.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildProxy'></a>
## BuildProxy `type`

##### Summary

Represents the Build object.

<a name='T-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute'></a>
## BuildStatusChangedTriggerAttribute `type`

##### Summary

Triggers a Function when a Build status is changed.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-AgentPoolIds'></a>
### AgentPoolIds `property`

##### Summary

Comma-separated list of Agent Pool IDs.
When specified, only Builds running in those Agent Pools will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-BuildDefinitionIds'></a>
### BuildDefinitionIds `property`

##### Summary

Comma-separated list of Build Definition IDs.
When specified, only Builds from those Build Definitions will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-BuildNumber'></a>
### BuildNumber `property`

##### Summary

When specified, only builds with that particular Build Number will be observed.
E.g.

"20221102.5"

.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-BuildReasons'></a>
### BuildReasons `property`

##### Summary

Comma-separated list of reasons for build to be triggered.
When specified, only builds caused by those reasons will be observed.
List of allowed values: .
E.g.

"Manual,PullRequest,Schedule"

.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

##### Summary

When specified, the Function will only be triggered when Build Status changes FROM this value.
List of allowed values: .
E.g.

"NotStarted"

.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-RepositoryId'></a>
### RepositoryId `property`

##### Summary

When specified, only builds from that repository will be observed.
E.g.

"14BAE3DC-067A-4A07-8BA9-1223646C9F44"

.
TODO: needs to be used together with RepositoryType, so doesn't work yet. Replace with RepositoryName.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-RequestedFor'></a>
### RequestedFor `property`

##### Summary

When specified, only builds triggered by that particular person will be observed.
E.g.

"john@doe.com"

.

<a name='P-AzFunc4DevOps-AzureDevOps-BuildStatusChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

##### Summary

When specified, the Function will only be triggered when Build Status changes TO this value.
List of allowed values: .
E.g.

"Completed"

.

<a name='T-AzFunc4DevOps-AzureDevOps-GitClientAttribute'></a>
## GitClientAttribute `type`

##### Summary

Injects GitHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-ProjectAttribute'></a>
## ProjectAttribute `type`

##### Summary

Binds to a [ProjectProxy](#T-AzFunc4DevOps-AzureDevOps-ProjectProxy 'AzFunc4DevOps.AzureDevOps.ProjectProxy') by its name.
Input only.

<a name='T-AzFunc4DevOps-AzureDevOps-ProjectClientAttribute'></a>
## ProjectClientAttribute `type`

##### Summary

Injects ProjectHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-ProjectProxy'></a>
## ProjectProxy `type`

##### Summary

Represents the TeamProject object.

<a name='T-AzFunc4DevOps-AzureDevOps-PullRequestProxy'></a>
## PullRequestProxy `type`

##### Summary

Represents the GitPullRequest object.

<a name='T-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute'></a>
## PullRequestStatusChangedTriggerAttribute `type`

##### Summary

Triggered when a Pull Request changes its Status.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

##### Summary

When specified, the Function will only be triggered when Pull Request Status changes FROM this value.
Allowed values: [PullRequestStatusEnum](#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusEnum 'AzFunc4DevOps.AzureDevOps.PullRequestStatusEnum').
E.g.

"Draft"

.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-Repository'></a>
### Repository `property`

##### Summary

When specified, only Pull Requests in this Repository will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-SourceBranch'></a>
### SourceBranch `property`

##### Summary

When specified, only Pull Requests from this Source Branch will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-TargetBranch'></a>
### TargetBranch `property`

##### Summary

When specified, only Pull Requests into this Target Branch will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-PullRequestStatusChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

##### Summary

When specified, the Function will only be triggered when Pull Request Status changes TO this value.
Allowed values: [PullRequestStatusEnum](#T-AzFunc4DevOps-AzureDevOps-PullRequestStatusEnum 'AzFunc4DevOps.AzureDevOps.PullRequestStatusEnum').
E.g.

"Completed"

.

<a name='T-AzFunc4DevOps-AzureDevOps-PullRequestStatusEnum'></a>
## PullRequestStatusEnum `type`

##### Summary

Possible Pull Request statuses.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseClientAttribute'></a>
## ReleaseClientAttribute `type`

##### Summary

Injects ReleaseHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute'></a>
## ReleaseCreatedTriggerAttribute `type`

##### Summary

Triggered when a new Release is created.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute-CreatedBy'></a>
### CreatedBy `property`

##### Summary

When specified, only Releases triggered by this user will be observed.
E.g.

"john@doe.com"

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute-ReleaseDefinitionId'></a>
### ReleaseDefinitionId `property`

##### Summary

When specified, only Releases from this Release Definition will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseCreatedTriggerAttribute-ReleaseFolderPath'></a>
### ReleaseFolderPath `property`

##### Summary

When specified, only Releases from this folder will be observed.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentAttribute'></a>
## ReleaseEnvironmentAttribute `type`

##### Summary

Output-only binding for [ReleaseEnvironmentProxy](#T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy 'AzFunc4DevOps.AzureDevOps.ReleaseEnvironmentProxy') object.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy'></a>
## ReleaseEnvironmentProxy `type`

##### Summary

Represents the [ReleaseEnvironment](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-ReleaseEnvironment 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.ReleaseEnvironment') (aka Release Stage) object

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy-AllEnvironments'></a>
### AllEnvironments `property`

##### Summary

References to all other Environments (Stages) of this Release.
Navigate to them by their name.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy-ReleaseProxy'></a>
### ReleaseProxy `property`

##### Summary

Reference to parent Release

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentProxy-ResultValues'></a>
### ResultValues `property`

##### Summary

Result Values of this Release Environment (Stage).
To output a result value, create a shell (bash, cmd, etc.) task, that has "AzFunc4DevOps" in its name
and prints "<AzFunc4DevOps.MyResult>my-value</AzFunc4DevOps.MyResult>" to stdout.
Then "MyResult"="my-value" will appear in this map.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatus'></a>
## ReleaseEnvironmentStatus `type`

##### Summary

When returned from a Function, changes the state of given Release Environment (aka Release Stage)

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatus-ReleaseEnvironmentId'></a>
### ReleaseEnvironmentId `property`

##### Summary

ID of this Release Environment (Stage)

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatus-ReleaseId'></a>
### ReleaseId `property`

##### Summary

ID of the Release this Environment (Stage) belongs to.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusAttribute'></a>
## ReleaseEnvironmentStatusAttribute `type`

##### Summary

Output-only binding for [](#!-ReleaseEnvironmentStatusProxy 'ReleaseEnvironmentStatusProxy') object.
Used mostly for triggering Release Environments (Stages) and setting their Variables.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute'></a>
## ReleaseEnvironmentStatusChangedTriggerAttribute `type`

##### Summary

Triggered when a Release Environment (Stage) changes its Status.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-CreatedBy'></a>
### CreatedBy `property`

##### Summary

When specified, only Releases created by this user will be observed.
E.g.

"john@doe.com"

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

##### Summary

When specified, the Function will only be triggered when Release Environment Status changes FROM this value.
Allowed values: [EnvironmentStatus](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-EnvironmentStatus 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.EnvironmentStatus').
E.g.

"NotStarted"

.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseDefinitionId'></a>
### ReleaseDefinitionId `property`

##### Summary

When specified, only Releases from this Release Definition will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseEnvironmentId'></a>
### ReleaseEnvironmentId `property`

##### Summary

When specified, only this particular Release Environment (Stage) will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseEnvironmentName'></a>
### ReleaseEnvironmentName `property`

##### Summary

When specified, only Release Environments (Stages) with this particular name will be observed.
E.g.

"Stage 1"

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ReleaseFolderPath'></a>
### ReleaseFolderPath `property`

##### Summary

When specified, only Releases from this Folder will be observed.

<a name='P-AzFunc4DevOps-AzureDevOps-ReleaseEnvironmentStatusChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

##### Summary

When specified, the Function will only be triggered when Release Environment Status changes TO this value.
Allowed values: [EnvironmentStatus](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-EnvironmentStatus 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.EnvironmentStatus').
E.g.

"Succeeded"

.

<a name='T-AzFunc4DevOps-AzureDevOps-ReleaseProxy'></a>
## ReleaseProxy `type`

##### Summary

Represents the [Release](#T-Microsoft-VisualStudio-Services-ReleaseManagement-WebApi-Release 'Microsoft.VisualStudio.Services.ReleaseManagement.WebApi.Release') object

<a name='T-AzFunc4DevOps-AzureDevOps-TestAttachmentProxy'></a>
## TestAttachmentProxy `type`

##### Summary

Represents a Test Case Step File Attachment

<a name='T-AzFunc4DevOps-AzureDevOps-TestCaseAttribute'></a>
## TestCaseAttribute `type`

##### Summary

Binds to a [TestCaseProxy](#T-AzFunc4DevOps-AzureDevOps-TestCaseProxy 'AzFunc4DevOps.AzureDevOps.TestCaseProxy') (a Work Item with Type = "Test Case").
Input/Output.

<a name='T-AzFunc4DevOps-AzureDevOps-TestCaseId'></a>
## TestCaseId `type`

##### Summary

Combines Test Case ID and a list of Test Configuration Ids ('Windows', 'Linux' etc.) assigned to it.

<a name='P-AzFunc4DevOps-AzureDevOps-TestCaseId-ConfigurationIds'></a>
### ConfigurationIds `property`

##### Summary

(Optional) IDs of Test Configurations assigned to this Test Case.

<a name='P-AzFunc4DevOps-AzureDevOps-TestCaseId-Id'></a>
### Id `property`

##### Summary

Work Item ID of this Test Case.

<a name='T-AzFunc4DevOps-AzureDevOps-TestCaseProxy'></a>
## TestCaseProxy `type`

##### Summary

Represents the 'Test Case' work item.

<a name='P-AzFunc4DevOps-AzureDevOps-TestCaseProxy-TestSteps'></a>
### TestSteps `property`

##### Summary

List of Steps in this Test Case

<a name='T-AzFunc4DevOps-AzureDevOps-TestPlanClientAttribute'></a>
## TestPlanClientAttribute `type`

##### Summary

Injects TestPlanHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-TestStepProxy'></a>
## TestStepProxy `type`

##### Summary

Represents a Test Case Step

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Attachments'></a>
### Attachments `property`

##### Summary

List of attachments (screenshots, images, documents etc.), that belong to this Test Step.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Description'></a>
### Description `property`

##### Summary

Arbitrary description.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-ExpectedResult'></a>
### ExpectedResult `property`

##### Summary

Expected result of this step.
E.g.

"Browser windows opens"

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Id'></a>
### Id `property`

##### Summary

ID of this Test Step.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-SharedStepId'></a>
### SharedStepId `property`

##### Summary

If this is a shared step, here comes its ID.

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-TestStepType'></a>
### TestStepType `property`

##### Summary

Test Step Type. 
Allowed values: [TestStepType](#T-Microsoft-TeamFoundation-TestManagement-WebApi-TestStepType 'Microsoft.TeamFoundation.TestManagement.WebApi.TestStepType')

<a name='P-AzFunc4DevOps-AzureDevOps-TestStepProxy-Title'></a>
### Title `property`

##### Summary

Action text.
E.g.

"Open browser window"

<a name='T-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute'></a>
## TestSuiteAttribute `type`

##### Namespace

AzFunc4DevOps.AzureDevOps

##### Summary

Binds to a [TestSuiteProxy](#T-AzFunc4DevOps-AzureDevOps-TestSuiteProxy 'AzFunc4DevOps.AzureDevOps.TestSuiteProxy') (a collection of Test Cases).
Input/Output.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute-Id'></a>
### Id `property`

##### Summary

(Optional) ID of a particular Test Suite.
If not specified, binds to parent Test Plan's Root (aka default) Test Suite.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteAttribute-PlanId'></a>
### PlanId `property`

##### Summary

ID of parent Test Plan. Integer number.
Required.

<a name='T-AzFunc4DevOps-AzureDevOps-TestSuiteProxy'></a>
## TestSuiteProxy `type`

##### Summary

Represents the 'Test Suite' object.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteProxy-OriginalJson'></a>
### OriginalJson `property`

##### Summary

Snapshot of this object, in JSON form. Used for change detection.

<a name='P-AzFunc4DevOps-AzureDevOps-TestSuiteProxy-TestCases'></a>
### TestCases `property`

##### Summary

List of Test Cases in this Test Suite.

<a name='T-AzFunc4DevOps-AzureDevOps-VssConnectionAttribute'></a>
## VssConnectionAttribute `type`

##### Summary

Injects VssConnection instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkClientAttribute'></a>
## WorkClientAttribute `type`

##### Summary

Injects WorkHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemAttribute'></a>
## WorkItemAttribute `type`

##### Summary

Binds to a [WorkItemProxy](#T-AzFunc4DevOps-AzureDevOps-WorkItemProxy 'AzFunc4DevOps.AzureDevOps.WorkItemProxy') (a generic Work Item instance).
Input/Output.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemAttribute-Id'></a>
### Id `property`

##### Summary

ID of a Work Item to bind to. Should only be used for Input bindings.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemChange'></a>
## WorkItemChange `type`

##### Summary

Represents a change in a Work Item. Used as a Function's parameter type for [WorkItemChangedTriggerAttribute](#T-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute').

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChange-NewVersion'></a>
### NewVersion `property`

##### Summary

The new state of a Work Item.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChange-OldVersion'></a>
### OldVersion `property`

##### Summary

The previous state of a Work Item.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute'></a>
## WorkItemChangedTriggerAttribute `type`

##### Summary

Triggers a Function when a Work Item is changed. Changes are detected by watching Work Item's revision numbers.
Function's parameter should be of [WorkItemChange](#T-AzFunc4DevOps-AzureDevOps-WorkItemChange 'AzFunc4DevOps.AzureDevOps.WorkItemChange') type.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.
Use [WiqlQueryWhereClause](#P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-WiqlQueryWhereClause 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute.WiqlQueryWhereClause') property to restrict the kind of Work Items to be triggered for.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FieldName'></a>
### FieldName `property`

##### Summary

Name of specific Field to watch for changes in.
E.g.

"System.Title"

.
When specified, the Function will only be triggered when that Field's value changes.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FromValue'></a>
### FromValue `property`

##### Summary

Should be used together with [FieldName](#P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FieldName 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute.FieldName').
When specified, the Function will only be triggered when that Field's value changes FROM this value to some other value.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-ToValue'></a>
### ToValue `property`

##### Summary

Should be used together with [FieldName](#P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-FieldName 'AzFunc4DevOps.AzureDevOps.WorkItemChangedTriggerAttribute.FieldName').
When specified, the Function will only be triggered when that Field's value changes TO this value.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemChangedTriggerAttribute-WiqlQueryWhereClause'></a>
### WiqlQueryWhereClause `property`

##### Summary

WIQL WHERE filter.
E.g.

"[Work Item Type] = 'User Story'"

.
When specified, the Function will only be triggered for items, that satisfy that filter.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemClientAttribute'></a>
## WorkItemClientAttribute `type`

##### Summary

Injects WorkHttpClient instance into your Function.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute'></a>
## WorkItemCreatedTriggerAttribute `type`

##### Summary

Triggered when a new Work Item is created.
Currently retries every 1 minute FOREVER. Make sure to handle your exceptions.
Use [WiqlQueryWhereClause](#P-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute-WiqlQueryWhereClause 'AzFunc4DevOps.AzureDevOps.WorkItemCreatedTriggerAttribute.WiqlQueryWhereClause') property to restrict the kind of Work Items to be triggered for.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemCreatedTriggerAttribute-WiqlQueryWhereClause'></a>
### WiqlQueryWhereClause `property`

##### Summary

WIQL WHERE filter.
E.g.

"[Work Item Type] = 'User Story'"

.
When specified, the Function will only be triggered for items, that satisfy that filter.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemProxy'></a>
## WorkItemProxy `type`

##### Summary

Represents a generic Work Item.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-AreaId'></a>
### AreaId `property`

##### Summary

System.AreaId field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-AreaPath'></a>
### AreaPath `property`

##### Summary

System.AreaPath field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-AuthorizedDate'></a>
### AuthorizedDate `property`

##### Summary

System.AuthorizedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-ChangedBy'></a>
### ChangedBy `property`

##### Summary

System.ChangedBy field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-ChangedDate'></a>
### ChangedDate `property`

##### Summary

System.ChangedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-CompletedWork'></a>
### CompletedWork `property`

##### Summary

Microsoft.VSTS.Scheduling.CompletedWork field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-CreatedBy'></a>
### CreatedBy `property`

##### Summary

System.CreatedBy field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-CreatedDate'></a>
### CreatedDate `property`

##### Summary

System.CreatedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Description'></a>
### Description `property`

##### Summary

System.Description field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Effort'></a>
### Effort `property`

##### Summary

Microsoft.VSTS.Scheduling.Effort field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-IterationId'></a>
### IterationId `property`

##### Summary

System.IterationId field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-IterationPath'></a>
### IterationPath `property`

##### Summary

System.IterationPath field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-OriginalEstimate'></a>
### OriginalEstimate `property`

##### Summary

Microsoft.VSTS.Scheduling.OriginalEstimate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-OriginalJson'></a>
### OriginalJson `property`

##### Summary

Snapshot of this object, in JSON form. Used for change detection.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Parent'></a>
### Parent `property`

##### Summary

System.Parent field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Priority'></a>
### Priority `property`

##### Summary

Microsoft.VSTS.Common.Priority field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Reason'></a>
### Reason `property`

##### Summary

System.Reason field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-RemainingWork'></a>
### RemainingWork `property`

##### Summary

Microsoft.VSTS.Scheduling.RemainingWork field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-RevisedDate'></a>
### RevisedDate `property`

##### Summary

System.RevisedDate field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Severity'></a>
### Severity `property`

##### Summary

Microsoft.VSTS.Common.Severity field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-State'></a>
### State `property`

##### Summary

System.State field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-TeamProject'></a>
### TeamProject `property`

##### Summary

System.TeamProject field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-Title'></a>
### Title `property`

##### Summary

System.Title field.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemProxy-WorkItemType'></a>
### WorkItemType `property`

##### Summary

System.WorkItemType field.

<a name='T-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute'></a>
## WorkItemsAttribute `type`

##### Summary

Binds to an IEnumerable<WorkItemProxy>.
Use [WiqlQueryWhereClause](#P-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute-WiqlQueryWhereClause 'AzFunc4DevOps.AzureDevOps.WorkItemsAttribute.WiqlQueryWhereClause') property to specify a WIQL query for items to be returned.

<a name='P-AzFunc4DevOps-AzureDevOps-WorkItemsAttribute-WiqlQueryWhereClause'></a>
### WiqlQueryWhereClause `property`

##### Summary

WIQL WHERE filter for Work Items to be returned.
E.g.

"[Work Item Type] = 'User Story'"

.
