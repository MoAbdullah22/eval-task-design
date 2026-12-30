# Verification

- Repository: `xissburg/edyn` at `e1d9820a388fecfa175ca52bab4cf9c56d49c2c6`
- Checked: the upstream repository's HEAD is exactly this commit, and `git apply --check test.patch`
  at that commit reports no conflicts for any of the three files it touches.
- Checked: every name the statement pins exists at that commit except the one it adds.
  `constraint_base` carries `body` as two entities, `point_constraint` has `prepare` and
  `store_applied_impulses`, `hinge_constraint` has `solve_position`, `make_constraint` and
  `clear_constraint` are as described, and `register_external_constraints` appears nowhere in the
  tree.

Not checked here: the suite was not executed. It needs clang, a full CMake build of edyn, entt and
GoogleTest, and about ten minutes on two cores, which this authoring environment does not have. The
Dockerfile is the place to run it.
