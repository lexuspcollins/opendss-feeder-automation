# OpenDSS Feeder Automation Project

A personal project by Lexus P. Collins, MBA, Distribution System Operator.

## Purpose

Design and build a 12.47 kV radial distribution feeder model in OpenDSS, perform power flow and short circuit studies on it, and implement and validate a FLISR (Fault Location, Isolation, and Service Restoration) sequence, documented to implementation standard: for every step, the model file and the output it produced are published together.

## Status

- Step 1 complete: substation source and 12.47 kV distribution bus modeled and solved. Baseline power flow converged at 1.000 pu with zero losses. See steps/step-01-source-and-bus.dss and steps/step-01-output.md.
- Step 2 in progress: first mainline segment out of the substation.
- Planned: mainline and lateral build-out, protective devices (feeder breaker, reclosers, fuses), normally open tie, fault study, FLISR implementation and validation.

## Method

The feeder is self-authored in OpenDSS Designer. Each element is added one at a time and solved before the next is added, so every result in this repository traces to a specific, documented change in the model.

## Contents

- steps/ — the .dss model file and recorded output for each completed step
