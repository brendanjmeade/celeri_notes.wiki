`"smoothing_weight"`: float, weight for Laplacian smoothing

`"n_modes_strike_slip"`: int, number of eigenmodes in the strike-slip direction

`"n_modes_dip_slip"`: int, number of eigenmodes in the dip-slip direction

`"top_slip_rate_constraint"`: int, 0/1 flag to force slip on top elements to zero

`"bot_slip_rate_constraint"`: int, 0/1 flag to force slip on bottom elements to zero

`"side_slip_rate_constraint"`: int, 0/1 flag to force slip on side elements to zero

`"top_slip_rate_weight"`: float, weight for zero-slip constraint on top elements

`"bot_slip_rate_weight"`: float, weight for zero-slip constraint on bottom elements

`"side_slip_rate_weight"`: float, weight for zero-slip constraint on side elements

`"a_priori_slip_filename"`: string, filename containing a priori slip rates (not used) (@brendanjmeade: UNUSED. BUT I THINK WE SHOULD KEEP BECAUSE I RECALL THAT IT WAS USEFUL THE PAST?)

`"ss_slip_constraint_idx"`: array, element indices for a priori strike-slip rates

`"ss_slip_constraint_rate"`: array, a priori strike-slip rates

`"ss_slip_constraint_sig"`: array, a priori strike-slip rate uncertainties (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"ss_slip_constraint_weight"`: array, a priori strike-slip rate weights (unused, controlled by command.tri_con_weight) (@brendanjmeade: UNUSED. REMOVE.)

`"ds_slip_constraint_idx"`: array, element indices for a priori dip-slip rates

`"ds_slip_constraint_rate"`: array, a priori dip-slip rates

`"ds_slip_constraint_sig"`: array, a priori dip-slip rate uncertainties (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"ds_slip_constraint_weight"`: array, a priori dip-slip rate weights (unused, controlled by command.tri_con_weight) (@brendanjmeade: UNUSED. REMOVE.)

`"coupling_constraint_idx"`: array, element indices for a priori coupling fractions (unused, should clean get_tde_slip_rate_constraints) (@brendanjmeade: Looks used in celeri near line: 2955: if len(meshes[i].coupling_constraint_idx) > 0) (@jploveless: True, but it looks like it's only used to define an index, but it doesn't look like these constraints are ever used. That's further signaled by the fact that coupling_constraint_frac is truly unused)

`"coupling_constraint_frac"`: array, a priori coupling fractions (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"coupling_constraint_sigma"`: array, a priori coupling fraction uncertainties (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"coupling_constraint_weight"`: array, a priori coupling fraction weights (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"qp_mesh_tde_bound"`: int (0/1 flag), purpose unclear (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"qp_mesh_tde_slip_rate_lower_bound_ss"`: float, QP strike-slip rate lower bound

`"qp_mesh_tde_slip_rate_upper_bound_ss"`: float, QP strike-slip rate upper bound

`"qp_mesh_tde_slip_rate_lower_bound_ds"`: float, QP dip-slip rate lower bound

`"qp_mesh_tde_slip_rate_upper_bound_ds"`: float, QP dip-slip rate upper bound

`"qp_mesh_tde_bound_coupling"`: int (0/1 flag), purpose unclear (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"qp_mesh_tde_slip_rate_lower_bound_ss_coupling"`: float, QP strike-slip coupling lower bound

`"qp_mesh_tde_slip_rate_upper_bound_ss_coupling"`: float, QP strike-slip coupling upper bound

`"qp_mesh_tde_slip_rate_lower_bound_ds_coupling"`: float, QP dip-slip coupling lower bound

`"qp_mesh_tde_slip_rate_upper_bound_ds_coupling"`: float, QP dip-slip coupling upper bound

`"iterative_coupling_smoothing_length_scale"`: float, length scale for smoothing kinematic slip distribution for bounded coupling. Squared in denominator of Gaussian smoothing operator

`"iterative_coupling_linear_slip_rate_reduction_factor"`: float (<1), adjustment factor for each iteration's reduction of slip rate bounds

`"iterative_coupling_kinematic_slip_regularization_scale"`: float (>0), absolute value of minimum kinematic slip rate (to prevent coupling from blowing up)

`"mesh_tde_bound"`: int (0/1 flag), purpose unclear (unused) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_slip_rate_bound_lower_ss"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_slip_rate_bound_upper_ss"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_slip_rate_bound_lower_ds"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_slip_rate_bound_upper_ds"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_coupling_bound"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_coupling_bound_lower_ss"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_coupling_upper_ss"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_coupling_lower_ds"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_coupling_upper_ds"`: int, purpose unclear (unused, replaced by qp*?) (@brendanjmeade: UNUSED. REMOVE.)

`"mesh_tde_modes_bc_weight"`: float, weight of slip rate constraints for eigenmode approach