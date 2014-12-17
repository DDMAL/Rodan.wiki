Only *valid* `Workflow`s can be used to create `WorkflowRun`s. In order to be valid, a `Workflow` must have all its elements (`WorkflowJob`, `InputPort`, `OutputPort`, `Connection`, `ResourceAssignment`, `ResourceCollection`) valid, and its *workflow graph* valid.

1. For any `WorkflowJob` in the `Workflow`:
 * it has at least one `OutputPort`
 * the number of its `InputPort` and `OutputPort` should satisfy the requirements of `InputPortType` and `OutputPortType` of corresponding `Job`
 * each field in its `setting` should satisfy the requirements of the corresponding `Job`

2. For any `InputPort` in the `Workflow`:
 * its `InputPortType` must belong to the underlying `Job`
 * it should not be connected to more than one `Connection` or `ResourceAssignment`
 * it should have at least one `Connection` or `ResourceAssignment`

3. For any `OutputPort` in the `Workflow`:
 * its `OutputPortType` must belong to the underlying `Job`

4. For any `Connection` that connects two `WorkflowJob`s in the `Workflow`:
 * the `resource_type` of related `OutputPort` should agree with `InputPort`

5. For `ResourceCollection`s in the `Workflow`:
 * no empty `ResourceCollection` is allowed.
 * There should be only one `ResourceCollection` who has more than one `Resource`s.

6. For any `ResourceAssignment` that connects to a `WorkflowJob` in the `Workflow`:
 * it should associate only one `Resource` (in the same `Project` as `InputPort`) or `ResourceCollection` (in the same `Workflow` as `InputPort`) (which is validated when creating the `ResourceAssignment` object).
 * the resource must be ready (`has compat_resource_file`)
 * the resource type of related `InputPort` should agree with assigned `Resource` or `ResourceCollection`.

7. Finally, the *workflow graph* should:
 * be nonempty (have at least one `WorkflowJob`)
 * be connected, i.e., from any `WorkflowJob` it is possible to reach every other `WorkflowJob` in the `Workflow` (treating the `Workflow`'s connections as undirected)
 * have no cycles.


## Workflow Graph Validity Check Algorithm

*Note: two basic algorithms below would help understand this algorithm. It uses disjoint-set data structure and its representations: http://en.wikipedia.org/wiki/Disjoint-set_data_structure.*

**Step 0** If there are no `WorkflowJob`s, the graph is empty. Terminate the algorithm.

**Step 1** Initialize variable `visited_set_global <- ∅`. Let `U` denotes to the universal set containing all `WorkflowJob`s.

**Step 2** Initialize disjoint-set data structure: for every `WorkflowJob` as `v`, perform `MakeSet(v)`.

**Step 3** Perform following "integrated depth-first-search" subroutine on an arbitrary `WorkflowJob` in `U\visited_set_global` as `w`:
 + If `WorkflowJob ∈ visited_set_global`, terminate current subroutine.
 + `visited_set_global <- visited_set_global ∪ {WorkflowJob}`
 + Find all distinct `WorkflowJob`s whose `input_port`s are connected to `output_port`s of `w`, for every of them as `v`:
   - perform "integrated depth-first-search" subroutine on `v`.
   - if `Find(w) == Find(v)`, the graph HAS a cycle. Terminate the whole algorithm.
 + For these `v`s again:
   - perform `Union(w, v)`.

**Step 4** If `U\visited_set_global ≠ ∅`, jump to **Step 2**

**Step 5** If `∃w, v   s.t., Find(w) ≠ Find(v)`, the graph is NOT connected. Terminate the algorithm.

**Step 6** Declare that the graph is connected and has no cycles.



#### Basic Algorithm: Workflow Graph Connectivity Check

**Step 1** Initialize variable `visited_set <- ∅`. Let `U` denotes to the universal set containing all `WorkflowJob`s.

**Step 2** Perform following "undirected depth-first-search" subroutine on an arbitrary `WorkflowJob`:
 + If `WorkflowJob ∈ visited_set`, terminate current subroutine.
 + `visited_set <- visited_set ∪ {WorkflowJob}`
 + Find all distinct `WorkflowJob`s connected to current `WorkflowJob` (in both directions), and perform "undirected depth-first-search" subroutine on every of them.

**Step 3** If `U\visited_set ≠ ∅`, the graph is NOT connected. Otherwise the graph IS connected.

#### Basic Algorithm: Workflow Graph No Cycle Check

**Step 1** Initialize variable `visited_set_global <- ∅`. Let `U` denotes to the universal set containing all `WorkflowJob`s.

**Step 2** Initialize variable `visited_set <- ∅`, and perform following "directed depth-first-search" subroutine on an arbitrary `WorkflowJob` in `U\visited_set_global` as `w`:
 + If `WorkflowJob ∈ visited_set_global`, terminate current subroutine.
 + `visited_set_global <- visited_set_global ∪ {w}`
 + `visited_set <- visited_set_global ∪ {w}`
 + Find all distinct `WorkflowJob`s whose `input_port`s are connected to `output_port`s of `w`, for every of them as `v`:
   - perform "directed depth-first-search" subroutine on `v`.
   - if `v ∈ visited_set`, the graph HAS a cycle. Terminate the whole algorithm.
 + For these `v`s again:
   - perform `visited_set <- visited_set ∪ {v}`.

**Step 3** If `U\visited_set_global ≠ ∅`, jump to **Step 2**

**Step 4** Declare that the graph has no cycles.

###### Proof

Let `G={V, E}` denote to the connected directed graph of vertices and edges. Therefore `visited_set_global ⊆ V`.

According to the algorithm, every time after **Step 2** is completed, there must be no cycles within `visited_set_global`, and there must not exist an edge from `∀v1 ∈ visited_set_global` to `∀v2 ∈ V\visited_set_global` (otherwise `v2` should belong to `visited_set_global`).

Therefore, removing any `e ∈ E` related to any `v ∈ visited_set_global` does not decrease the number of cycles in the graph. Therefore, if graph `G'={V', E'}` with `V'=V\visited_set_global` has no cycles, graph `G` has no cycles.


## Some test cases

### Legend
![legend](images/legend.jpg)



### `test_loop()`
![loop test](images/test_loop.jpg)



### `test_merging_workflow()`
![merge test](images/test_merging_workflow.jpg)



### `test_branching_workflow()`
![branch test](images/test_branching_workflow.jpg)