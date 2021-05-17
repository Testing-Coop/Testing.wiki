# jUCMNav Semantics Requirements

\<form name="new"
action="%SCRIPTURLPATH%/edit%SCRIPTSUFFIX%/<span class="twiki-macro INTURLENCODE">%WEB%</span>/"\>

  - Add a new requirement: \<input type="text" name="topic"
    value="SEMReq" size="30" /\> \<input type="hidden"
    name="formtemplate" value="FormForReq" /\> \<input type="hidden"
    name="topicparent" value="%TOPIC%" /\> \<input type="hidden"
    name="onlywikiname" value="on" /\> \<input type="hidden"
    name="onlynewtopic" value="on" /\> \<input type="hidden"
    name="FormForReq.Author" value="Main.GunterMussbacher" /\> \<input
    type="submit" value="Create" /\> \<br\>(Requirement name format is
    SEMReqNameOfRequirement)

\</form\>

The following requirements are compiled from the WER 2007 paper on [Use
Case Maps Semantics](UCM.VirLibWer2007Semantics), the TAOSD 2007 journal
paper on [Aspect-Oriented Use Case Maps](UCM.VirLibTaosd07), and
discussions about component instances, plug-in instances, and abstract
components. The list still needs to be compared and coordinated with the
requirements for the [current traversal mechanism](UcmScenarios) and the
requirements for the [UCM2CSM conversion](CoreScenarioModel).

<span class="twiki-macro SEARCH" data-search="SEMReq*" data-topic="SEMReq*" type="regex" scope="topic" data-order="topic" data-nosearch="on" data-nosummary="on" data-header="| *Name* | *Description* | *Type* | *Importance* | *Priority* | *Status* | *Dependencies* | *Date* |" data-format="| $formfield(Req Name) | $formfield(Description) | $formfield(Type) | $formfield(Importance) | $formfield(Priority) | $formfield(Status) | $formfield(Dependencies) | $date |"></span>

The following requirements impacts the definition or traversal of:

  - OR-forks: SEMReqDeferredChoice
  - stubs: SEMReqDeferredChoice, SEMReqMultipleChoice,
    SEMReqRepetitionCount, SEMReqSynchronizingStub
  - responsibilities: SEMReqRepetitionCount
  - scenario definitions: SEMReqDeferredChoice
  - components: SEMReqAbstractComponents, SEMReqComponentInstances,
    SEMReqInterleaving, SEMReqReplicationFactor
  - plug-in bindings: SEMReqAbstractComponents, SEMReqAoUCMTraversal
  - plug-in maps: SEMReqPluginInstances
