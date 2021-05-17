# Current Requirements

\<form name="new"
action="%SCRIPTURLPATH%/edit%SCRIPTSUFFIX%/<span class="twiki-macro INTURLENCODE">%WEB%</span>/"\>

  - Add a new requirement: \<input type="text" name="topic" value="Req"
    size="30" /\> \<input type="hidden" name="formtemplate"
    value="FormForReq" /\> \<input type="hidden" name="topicparent"
    value="%TOPIC%" /\> \<input type="hidden" name="onlywikiname"
    value="on" /\> \<input type="hidden" name="onlynewtopic" value="on"
    /\> \<input type="hidden" name="FormForReq.Author"
    value="Main.DanielAmyot" /\> \<input type="submit" value="Create"
    /\> \<br\>(Requirement name format is ReqNameOfRequirement)

\</form\>

<span class="twiki-macro SEARCH" data-search="Req*" data-topic="Req*" type="regex" scope="topic" data-order="topic" data-nosearch="on" data-nosummary="on" data-header="| *Name* | *Description* | *Type* | *Importance* | *Priority* | *Status* | *Dependencies* | *Date* |" data-format="| $formfield(Req Name) | $formfield(Description) | $formfield(Type) | $formfield(Importance) | $formfield(Priority) | $formfield(Status) | $formfield(Dependencies) | $date |"></span>

\----

# jUCMNav 2.0 Requirements

  - [List of jUCMNav 2.0 Requirements](JUCMNavRequirementsVer2)

\----

# Reports

  - [Requirements by authors](AuthorsOfReqReport).
  - [Verification strategies and related test
    cases](VerificationOfReqReport).
  - [Mandatory high/low with all information](MustDoReport)
  - Here is a [summary of the discussions](SummaryOfReqDiscussions)
    (risks, rationales, feasibility) related to our requirements.

\----

# Guidelines

Twiki.TWikiForms will be used to manage requirements. See
QuickTwikiFormsFacts for explanations on such forms.

  - Each new requirement goes into a new topic page starting with
    ***Req***
      - This also means ***no*** other topic page in this Wiki should
        have this prefix.
  - In the form, the name of the requirement should be the same as the
    topic page's.
  - The fields are briefly explained in FormForReq. Explanations also
    show as tool tips in the forms.
  - Make sure your names are well choses and your requirements well
    written.
      - Requirements should be testable, concise, unambiguous, feasible,
        etc. (note that this very sentence is *not* a requirement but
        more like a goal or even a wish...).
  - Do not hesitate to use the topic pages to discuss risks,
    feasibility, rationales, etc. for your requirements. Sign and date
    your comments.

\-- Main.DanielAmyot - 16 Jan 2005
