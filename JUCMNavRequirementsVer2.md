# jUCMNav 2.0 Requirements (GRL version)

\<form name="new"
action="%SCRIPTURLPATH%/edit%SCRIPTSUFFIX%/<span class="twiki-macro INTURLENCODE">%WEB%</span>/"\>

  - Add a new requirement: \<input type="text" name="topic"
    value="GRLReq" size="30" /\> \<input type="hidden"
    name="formtemplate" value="FormForReq" /\> \<input type="hidden"
    name="topicparent" value="%TOPIC%" /\> \<input type="hidden"
    name="onlywikiname" value="on" /\> \<input type="hidden"
    name="onlynewtopic" value="on" /\> \<input type="hidden"
    name="FormForReq.Author" value="Main.JeanFrancoisRoy" /\> \<input
    type="submit" value="Create" /\> \<br\>(Requirement name format is
    ReqNameOfRequirement)

\</form\>

<span class="twiki-macro SEARCH" data-search="GRLReq*" data-topic="GRLReq*" type="regex" scope="topic" data-order="topic" data-nosearch="on" data-nosummary="on" data-header="| *Name* | *Description* | *Type* | *Importance* | *Priority* | *Status* | *Dependencies* | *Date* |" data-format="| $formfield(Req Name) | $formfield(Description) | $formfield(Type) | $formfield(Importance) | $formfield(Priority) | $formfield(Status) | $formfield(Dependencies) | $date |"></span>

\-- Main.JeanFrancoisRoy - 26 Oct 2005
