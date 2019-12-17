The _AI Brain Graph_ comes packed with four types of nodes:

* _AI Brain State Node_
* _AI Transition Node_
* _AI Action Node_
* _AI Decision Node_

Additionally, when you work with Subgraph, you have access to:

* _AI Brain Subgraph Nodes_
* _AI State In Nodes_
* _AI Transition Out Nodes_

## AI Brain State Nodes
_(Available since 1.0.0)_

This node represents a single state in the MMTools _AI Brain_.
It comes with two input elements:

* _States In_: a list of entry points from other states transitions
* _Actions_: a list of actions that should be performed when entering the state itself

Additionally it has a single output element:

* _Transitions_: a list of transitions that will let the system exit from this state 

The _Set as starting state_ will set the state as the first one in the MMTools _AI Brain_ states list.

Each state should be given a unique name by right-clicking the header and choosing _Rename_.

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_001.png|alt=brain_state_node]]

## AI Transition Nodes
_(Available since 1.0.0)_

This node represents a single transition from a state in the MMTools _AI Brain_: a state can have more than one transition.
It comes with two input elements:

* _Decision_: a single _AI Decision Node_ that will let the AI Brain exit from the actual state
* _Input_: a single connection from the _AI Brain State_

Additionally it has two output elements:

* _True State_: a connection to the state that should be activated when the decision is true
* _False State_: a connection to the state that should be activated when the decision is false

If you wish, you can rename the node by right-clicking the header and choosing _Rename_ but this won't affect the AI generation.

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_002.png|alt=transition_node]]

_Note: a Transition node should always have an _AIDecision attached_

## AI Action Nodes
_(Available since 1.0.0)_

Action nodes are a graph representation of _AI Action_ components.

They comes with a single output element that should be connected to the state. This will tell the state itself that this action should be executed.

A node may have some parameters, corresponding with the MMTools _AIAction_ component.

The _Label_ field corresponds to the _AIAction Label_ attribute.

* _Decision_: a single _AI Decision Node_ that will let the AI Brain exit from the actual state

If you wish, you can rename the node by right-clicking the header and choosing _Rename_ but this won't affect the AI generation.
 
[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_003.png|alt=action_node]]

## AI Decision Nodes
_(Available since 1.0.0)_

Decision nodes are a graph representation of _AI Decision_ components.

They comes with a single output element that should be connected to a state transition. This will define the condition to exit the state.

A node may have some parameters, corresponding with the MMTools _AIDecision_ component.

The _Label_ field corresponds to the _AIDecision Label_ attribute.

If you wish, you can rename the node by right-clicking the header and choosing _Rename_ but this won't affect the AI generation.

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_004.png|alt=decision_node]]

## AI Brain Subgraph Nodes
_(Available since 1.1.0)_

A subgraph node is a special state node, that lets you create a subgraph with all decision/action logic.
You can create a subgraph asset and assign it to the _Subgraph_ field.

It can be set as a starting node (in this case its inner starting node will be used).

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_005.png|alt=subgraph_node]]

To connect the subgraph node to the main brain graph you can use:
* _AI State In Nodes_: that will create dynamic entry point to the subgraph node
* _AI Transition Out Nodes_: that will create dynamic output from the subgraph node

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_005_a.png|alt=subgraph_node]]

## AI State In Nodes
_(Available since 1.1.0)_

This node exposes an _AI Brain State_ node inside a subgraph to the parent brain graph.

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_006.png|alt=state_in_node]]

## AI Transition Out Nodes
_(Available since 1.1.0)_

This node exposes an _AI Transition_ node connection inside a subgraph to the parent brain graph.

[[https://github.com/thebitcave/ai-brain-graph-for-mmtools/blob/docs/doc-images/doc_007.png|alt=transition_out_node]]
