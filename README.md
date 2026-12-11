# Scalar metric response in two closed bounces

Reproduction materials for Ronald Bibb’s preprint *The scalar metric constraint and the exit potential of energy-growing perturbations in two closed bounces*. Reserved Zenodo DOI `10.5281/zenodo.25082543`.

- `ESM_1.zip` contains the exit-response verification programs, saved propagation inputs, interval bounds, and Linux replay instructions. Extract it in its own directory and read its README before replay.
- `ESM_2.zip` contains the comparison records, harmonic and family bounds, sampled time histories, and plotting scripts. Extract it separately. To regenerate the figures from the saved histories, run `python3 render_figures.py` from its root with NumPy and Matplotlib available.

Run `shasum -a 256 -c SHA256SUMS` to verify the two downloaded archives. Each supplement also has an internal file manifest. The exit calculations consume archived upstream propagation enclosures. The release supports replay at that boundary. Independent regeneration of all upstream certificates from the action remains outstanding.
