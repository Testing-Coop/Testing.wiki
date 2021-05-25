# jUCMNav 2.0 Requirements (GRL version)

| Name | Description | Type | Importance | Priority | Status | Dependencies | Date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [GRLReq Actor](GRLReqActor)| jUCMNav SHALL support the creation, naming, editing, resizing and moving actors  | Functional | Mandatory | Urgent | Implemented |  | 13 Sep 2006 - 21:43 |
| [GRLReq Actor Actor Bind](GRLReqActorActorBind)| jUCMNav SHALL support the creation, naming, editing, resizing and moving actors  | Functional | Mandatory | Urgent | Implemented | [GRL Req Actor](GRLReqActor) | 13 Sep 2006 - 21:52 |
| [GRLReq Actor Actor Unbind](GRLReqActorActorUnbind)| jUCMNav SHALL support the unbinding of an actor contained in (bound to) another actor.  | Functional | Mandatory | Urgent | Implemented | [GRL Req Actor](GRLReqActor) | 13 Sep 2006 - 21:53 |
| [GRLReq Actor Bind](GRLReqActorBind)| jUCMNav SHALL support the (containment) binding of intentional elements to an actor. | Functional | Mandatory | Urgent | Implemented | [GRL Req Actor](GRLReqActor), [GRLReq Intentional Element](GRLReqIntentionalElement) | 13 Sep 2006 - 21:55 |
| [GRLReq Actor Color](GRLReqActorColor)| jUCMNav SHOULD support line and fill color for actors  | GUI | Optional | Low | Implemented | [GRL Req Actor](GRLReqActor) | 13 Sep 2006 - 21:55 |
| [GRLReq Actor Ref](GRLReqActorRef)| jUCMNav SHALL support multiple references to the same actor definition | Functional | Mandatory | Urgent | Implemented |[GRL Req Actor](GRLReqActor) | 13 Sep 2006 - 21:56 |
| [GRLReq Actor Unbind](GRLReqActorUnbind)| jUCMNav SHALL support the unbinding of an intentional element contained in (bound to) an actor. | Functional | Mandatory | Urgent | Implemented | [GRL Req Actor](GRLReqActor), [GRLReq Intentional Element](GRLReqIntentionalElement) | 13 Sep 2006 - 21:56 |
| [GRLReq Association](GRLReqAssociation)| jUCMNav SHALL support associations between Grl intentional elements and UCM elements | Functional | Mandatory | Urgent | Implemented | [GRLReq Intentional Element](GRLReqIntentionalElement) | 13 Sep 2006 - 21:56 |
| [GRLReq Association Operational](GRLReqAssociationOperational)| jUCMNav SHALL support association between operational GRL elements and UCM elements | Functional | Mandatory | Urgent | Implemented | [GRLReq Association](GRLReqAssociation) | 13 Sep 2006 - 21:57 |
| [GRLReq Association Performance](GRLReqAssociationPerformance)| jUCMNav SHOULD report performance evaluation done with the UCM in the GRL model, through the associations, to calculate the evaluation level of the GRL elements | Goal | Future | Low | Proposed | [GRLReq Evaluation](GRLReqEvaluation), [GRLReq Association](GRLReqAssociation) | 31 Oct 2005 - 16:53 |
| [GRLReq Association Scenario](GRLReqAssociationScenario)| jUCMNav SHOULD shows UCM scenarios based on modifications coming from the associations with GRL elements  | Goal | Future | Low | Proposed | [Req Goal Traversal](ReqGoalTraversal), [GRLReq Association](GRLReqAssociation) | 31 Oct 2005 - 16:53 |
| [GRLReq Belief](GRLReqBelief)| jUCMNav SHALL support the creation, deletion, naming, editing, resizing, describing and moving of Beliefs | Functional | Mandatory | Urgent | Implemented |  | 13 Sep 2006 - 22:01 |
| [GRLReq Belief Color](GRLReqBeliefColor)| jUCMNav SHOULD support line, fill and text color for beliefs  | GUI | Optional | Low | Implemented | [GRLReq Belief](GRLReqBelief) | 13 Sep 2006 - 22:02 |
| [GRLReq Catalog](GRLReqCatalog)| jUCMNav SHALL allow users to create and edit URN reusable catalog. | Functional | Mandatory | Medium | Implemented |  | 13 Sep 2006 - 22:02 |
| [GRLReq Catalog Export](GRLReqCatalogExport)| jUCMNav SHOULD support exporting a URN model to a catalog | Functional | Mandatory | Medium | Implemented | [GRLReq Catalog](GRLReqCatalog) | 13 Sep 2006 - 22:03 |
| [GRLReq Catalog Grl Info](GRLReqCatalogGrlInfo)| jUCMNav SHALL support cataloguing grl intentional elements decomposition and contribution(correlation).  | Functional | Mandatory | Medium | Implemented | [GRLReq Intentional Element](GRLReqIntentionalElement) | 13 Sep 2006 - 22:03 |
| [GRLReq Catalog Import](GRLReqCatalogImport)| jUCMNav SHALL support importing catalog information into a URN model.  | Functional | Mandatory | Medium | Implemented | [GRLReq Intentional Element](GRLReqIntentionalElement) | 13 Sep 2006 - 22:03 |
\-- Main.JeanFrancoisRoy - 26 Oct 2005
