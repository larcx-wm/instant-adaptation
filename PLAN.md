# Instant adaptation

**Starter, written 28 December 2026. The test is not designed yet and nothing has been run.**

## The idea
Fit a world model to a new robot, tool or place from minutes of recording or a spec sheet, with no training run.

## Has anyone done it?
Nearly. No company was found that fits a world model to one machine's hidden weight, friction or wear without a training run; papers do that, while Skild AI and Dream Labs sell robot control models that cope with new bodies or tasks without retraining.

## What is still missing
No product was found that takes a customer's existing world model plus a few test movements and corrects it for one unit, or warns when that correction has gone stale. Nothing was found that learns a machine from its repair manual, and no maker-published library of per-gripper add-ons for world models was found. The papers were read as abstracts only and are mostly preprints. Only two searches were spent here, so a small vendor could have been missed.

## The simplest thing people would do instead
Give the model a memory of its recent experience, correct the motor commands instead of the model, or run a short tuning job on a few minutes of the robot's own data.

## How it could be tested
Small simulated test on the MacBook. This is a first guess.

## The test
Not designed yet. It needs the question, what gets compared, pass marks, and what would prove it wrong.

## Changes after this was written
None yet. Log each one with the time and the reason.
