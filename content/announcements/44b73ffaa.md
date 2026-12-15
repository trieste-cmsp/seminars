---
title: "Learning from few examples with quantum interference phases"
speaker: "Lara Faoro"
institution: "Google Quantum AI"
date: '2026-12-21'
time: '11:00'
location: "Aula 131, SISSA, Main Building"
---

# Abstract

Relative phases and wave interference lie at the heart of quantum mechanics, yet most quantum machine learning architectures emulate classical neural networks, basing decisions on real-valued quantities---expectation values of local observables or squared overlaps---and discarding the quantum phase. Here we introduce quantum phase interferometry for learning (QuPhIL), a quantum neuromorphic framework that instead operates a circuit as a trainable interferometer, in which ancillas control a variational unitary and their measurements yield the interference phase that serves both as the decision variable and as the training signal. Inputs map onto a circle or high-dimensional torus, where each class is a fixed anchor or the circular mean of a few examples, without a trained classical readout layer. A QuPhIL interferometer with only $449$ parameters rivals convolutional networks with $3$--$42$ times more parameters in learning new classes from a few examples, while losing less accuracy under unseen rotations of clothing images and handwritten characters. Understanding why yields a compact classical phase learner and two design requirements---local controlled operations and non-ergodic entangling dynamics---that keep the phase of a variational quantum circuit measurable, input-sensitive and free of barren plateaus without relying on classical simulability. We establish these features analytically and through extensive numerical simulations, and test them on a superconducting Willow processor, where QuPhIL interferometers enrol unseen digits without calibration, matching noiseless simulations, and train their own gates from measured phases alone, compensating for coherent errors that vary across the chip. A processor that learns and corrects itself from its own phases opens the way to tasks beyond image recognition and to testing whether quantum interferometers inaccessible to classical simulation learn more efficiently from scarce data than classical networks.
