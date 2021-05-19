# Current Requirements

| Name | Description | Type | Importance | Priority | Status | Dependencies | Date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Req Action Redo Many](ReqActionRedoMany)| jUCMNav SHOULD allow the user to redo many of the latest transformations or actions undone on the UCM model. | Functional | Optional | Low | Completed | [Req Action Undo Many](ReqActionUndoMany), [Req Action Redo One](ReqActionRedoOne) | 14 Jul 2005 - 13:20  |
| [Req Action Redo One](ReqActionRedoOne)| jUCMNav SHOULD allow the user to redo the latest undone transformation or action on the UCM model. | Functional | Optional | Low | Completed | [Req Action Undo One](ReqActionUndoOne) | 14 Jul 2005 - 13:20  |
| [Req Action Undo Many](ReqActionUndoMany)| jUCMNav SHOULD allow the user to undo many of the latest transformations or actions on the UCM model. | Functional | Optional | Medium | Completed | [Req Action Undo One](ReqActionUndoOne) | 14 Feb 2006 - 11:37 |
| [Req Action Undo One](ReqActionUndoOne)| jUCMNav SHALL allow the user to undo the latest transformation or action on the UCM model. | Functional | Optional | Urgent | Completed |  | 14 Jul 2005 - 13:21 |
| [Req ADLInteroperability](ReqADLInteroperability)| Given that UCM can be used both to discover architecture and to investigate it a move to some form of interoperability between ADL approaches such as Able/ACMEStudio (http://www.cs.cmu.edu/~acme/AcmeStudio/AcmeStudio.html)or XAch (http://www.isr.uci.edu/projects/xarchuci/) to support Software Architecture definiton or reverse engineering would be useful. | Goal| Future| Low | Proposed |  | 17 Oct 2005 - 21:34 |
| [Req Area Zoom Scroll](ReqAreaZoomScroll)| jUCMNav SHALL support the zooming the work area and scrolling.  | GUI | Mandatory | Low | Completed |  | 14 Jul 2005 - 13:22 |
| [Req Browse History](ReqBrowseHistory)| jUCMNav SHALL support the browsing of the history of navigation (previous/next).  | GUI | Mandatory | Medium | Completed |  | 14 Jul 2005 - 13:21 |
| [Req Browse Model](ReqBrowseModel)| jUCMNav SHALL support browsing and selecting the UCMs and their elements in a tree structure on a panel different from the main work area.  | GUI | Mandatory | Urgent | Completed |  | 14 Jul 2005 - 13:21 |
| [Req Char Bound Start End](ReqCharBoundStartEnd)| jUCMNav SHOULD display between accolades the parent stub's IN/OUT labels bound to the start/end points, when the map is a plug-in (e.g., thestart{IN1}, theend{OUT3}).  | GUI | Optional | Low | Approved |  | 16 Feb 2005 - 17:24 |
| [Req Char Conditions](ReqCharConditions)| jUCMNav SHALL display conditions on branches between square brackets (e.g., [condition]). | GUI | Mandatory | Low | Completed |  | 14 Jul 2005 - 13:24 |
| [Req Char Multi Lingual](ReqCharMultiLingual)| jUCMNav SHOULD support a multi-lingual character code for capturing labels and descriptions. | GUI | Optional | Low | Completed |  | 14 Jul 2005 - 13:24 |
| [Req Char Signatures](ReqCharSignatures)| jUCMNav is INTENDED to display the type signatures of start and end points between parenthesis. | GUI | Optional | Low | Approved |  | 17 Feb 2005 - 13:32 |
| [Req Char Stub In Out](ReqCharStubInOut)| jUCMNav SHALL display the stub entry/exit segment labels (e.g., IN1, IN2, OUT1, OUT2) in gray, uppercase, and with a smaller font size. | GUI | Mandatory | Low | Completed |  | 14 Jul 2005 - 13:24 |
| [Req Comments](ReqComments)| jUCMNav SHOULD allow the creation, resising, deletion, and display of user-defined comments anywhere on a diagram. | Functional | Optional | Low | Approved |  | 16 Feb 2005 - 17:32 |


# jUCMNav 2.0 Requirements

  - [List of jUCMNav 2.0 Requirements](JUCMNavRequirementsVer2)



# Reports

  - [Requirements by authors](AuthorsOfReqReport).
  - [Verification strategies and related test
    cases](VerificationOfReqReport).
  - [Mandatory high/low with all information](MustDoReport)
  - Here is a [summary of the discussions](SummaryOfReqDiscussions)
    (risks, rationales, feasibility) related to our requirements.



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
