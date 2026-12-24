# Same-screen state sequence

Keep the workspace and spatial anchors fixed. Label each state with its trigger and show what changed in the controls and feedback. Track the [editing state](contract.md) alongside each frame, including what survives navigation, cancellation or retry.

For example, invalid text can leave the model at r1. Repair can update the working value to r2 while the saved revision stays r1. After closing the draft, model undo restores the old value as r3. A late acknowledgement for r2 cannot mark r3 saved.

Check that each visible status agrees with the underlying revision. Verify [timing and interruption](../interaction-sketches.md) in the running interaction when available.
