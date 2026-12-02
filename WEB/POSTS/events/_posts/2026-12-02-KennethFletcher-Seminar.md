---
layout: post
title: Calibrating to the Wrong Target? How Histories Misstate Popularity Taste
---

Seminar by Dr. Kenneth Fletcher

When: 12:00 PM, Dec 2, 2026 (Wed)

Where: Web Lab (M-3-0732)

Personalized popularity debiasing calibrates each user's recommendations to that user's preference for popular items, estimated from their interaction history. However, interaction histories reflect both what recommenders choose to expose and what users choose to consume. We measure how this distorts the calibration target by comparing history-based preference with preference observed under random or complete exposure for the same users across four public datasets. We then decompose the difference into exposure mix and selection effects. Although recommenders favor popular items, interaction histories understate the typical user's mainstream preference by 0.055 on Yahoo! R3 and 0.042 on KuaiRand. This occurs because users and recommenders select less popular items that users like, while exposure offsets the effect only for light users. Histories also spread users too far apart, understating niche-looking users by 0.11- 0.15. When calibrated to interaction histories, recommendation lists contain too few popular items and deviate from exposure-free preference by 0.15 - 0.21 in head share. Correcting the target for both exposure mix and selection uses random feedback from 10% of users. Across three calibration methods and two backbones, this closes 52 - 66% of the remaining gap to an oracle target after smoothing on Yahoo! R3 and 89 - 96% on KuaiRand, without reducing accuracy.

