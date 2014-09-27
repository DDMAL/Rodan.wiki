Only *valid* `Workflow`s can be used to create `WorkflowRun`s. In order to be valid, a `Workflow` must have all its elements (`WorkflowJob`, `InputPort`, `OutputPort`, `Connection`, `ResourceAssignment`) valid, and its *workflow graph* valid.

1. For any `WorkflowJob` in the `Workflow`:
 * it has at least one `OutputPort`
 * the number of its `InputPort` and `OutputPort` should satisfy the requirements of `InputPortType` and `OutputPortType` of corresponding `Job`
 * each field in its `setting` should satisfy the requirements of the corresponding `Job`

2. For any `InputPort` in the `Workflow`:
 * it should be connected to only one `Connection` or `ResourceAssignment`

3. `OutputPort`s do not need validation.

4. For any `Connection` that connects two `WorkflowJob`s in the `Workflow`:
 * the `resource_type` of related `OutputPort` should agree with `InputPort`

5. For any `ResourceAssignment` that connects to a `WorkflowJob` in the `Workflow`:
 * its associated `Resource`s should be in the same project as `Workflow`, and with `processed=True`
 * it has at least one associated `Resource`
 * the resource type of related `InputPort` should agree with assigned resources

6. And globally, there is at most one `ResourceAssignment` associated with two or more `Resource`s.

7. Finally, the *workflow graph* should:
 * be nonempty (have at least one `WorkflowJob`)
 * be connected, i.e., from any `WorkflowJob` it is possible to reach every other `WorkflowJob` in the `Workflow` (treating the `Workflow`'s connections as undirected)  [see Workflow Graph Connectivity Check below]
 * have no cycles.  [see Workflow Graph No Cycle Check below]


## Basic Algorithm: Workflow Graph Connectivity Check

**Step 1** Initialize variable `visited_set <- ∅`. Let `U` denotes to the universal set containing all `WorkflowJob`s.

**Step 2** Perform following "undirected depth-first-search" subroutine on an arbitrary `WorkflowJob`:
 + If `WorkflowJob ∈ visited_set`, terminate current subroutine.
 + `visited_set <- visited_set ∪ {WorkflowJob}`
 + Find all distinct `WorkflowJob`s connected to current `WorkflowJob` (in both directions), and perform "undirected depth-first-search" subroutine on every of them.

**Step 3** If `U\visited_set ≠ ∅`, the graph is NOT connected. Otherwise the graph IS connected.

## Basic Algorithm: Workflow Graph No Cycle Check

**Step 1** Initialize variable `visited_set_global <- ∅`. Let `U` denotes to the universal set containing all `WorkflowJob`s.

**Step 2** Initialize variable `visited_set <- ∅`, and perform following "directed depth-first-search" subroutine on an arbitrary `WorkflowJob` in `U\visited_set_global`:
 + If `WorkflowJob ∈ visited_set`, the graph HAS a cycle. Terminate the whole algorithm.
 + If `WorkflowJob ∈ visited_set_global`, terminate current subroutine.
 + `visited_set_global <- visited_set_global ∪ {WorkflowJob}`
 + `visited_set <- visited_set ∪ {WorkflowJob}`
 + Find all distinct `WorkflowJob`s whose `input_port`s are connected to `output_port`s of current `WorkflowJob`, and perform "directed depth-first-search" subroutine on every of them.

**Step 3** If `U\visited_set_global ≠ ∅`, jump to **Step 2**

**Step 4** Declare that the graph has no cycles.

#### Proof

Let `G={V, E}` denote to the connected directed graph of vertices and edges. Therefore `visited_set_global ⊆ V`.

According to the algorithm, every time after **Step 2** is completed, there must be no cycles within `visited_set_global`, and there must not exist an edge from `∀v1 ∈ visited_set_global` to `∀v2 ∈ V\visited_set_global` (otherwise `v2` should belong to `visited_set_global`).

Therefore, removing any `e ∈ E` related to any `v ∈ visited_set_global` does not decrease the number of cycles in the graph. Therefore, if graph `G'={V', E'}` with `V'=V\visited_set_global` has no cycles, graph `G` has no cycles.


## Put them all together: Workflow Graph Validity Check

*Note: the final algorithm is based on Workflow Graph No Cycle Check. Differences are highlighted by italic. The final algorithm uses disjoint-set data structure and its representations: http://en.wikipedia.org/wiki/Disjoint-set_data_structure.*

**Step 0** If there are no `WorkflowJob`s, the graph is empty. Terminate the algorithm.

**Step 1** Initialize variable `visited_set_global <- ∅`. Let `U` denotes to the universal set containing all `WorkflowJob`s.

_**Step 2** Initialize disjoint-set data structure: for every `WorkflowJob` as `v`, perform `MakeSet(v)`._

**Step 3** Perform following "integrated depth-first-search" subroutine on an arbitrary `WorkflowJob` in `U\visited_set_global` as `w`:
 + If `WorkflowJob ∈ visited_set_global`, terminate current subroutine.
 + `visited_set_global <- visited_set_global ∪ {WorkflowJob}`
 + Find all distinct `WorkflowJob`s whose `input_port`s are connected to `output_port`s of `w`, for every of them as `v`:
   - _if `Find(w) == Find(v)`, the graph HAS a cycle. Terminate the whole algorithm._
   - otherwise, perform `Union(w, v)`, and perform "integrated depth-first-search" subroutine on `v`.

**Step 4** If `U\visited_set_global ≠ ∅`, jump to **Step 2**

_**Step 5** If `∃w, v   s.t., Find(w) ≠ Find(v)`, the graph is NOT connected. Terminate the algorithm._

**Step 6** Declare that the graph is connected and has no cycles.