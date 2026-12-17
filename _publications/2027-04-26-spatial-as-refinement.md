---
title: "Spatial-as-Refinement: Gated Graph Operators over Strong Temporal Predictors for Scalable Spatio-Temporal Forecasting"
collection: publications
category: conferences
area: forecasting
permalink: /publication/2027-spatial-as-refinement
date: 2027-04-26
venue: "ICLR 2027"
authors: "Vinh Pham, Jevon Twitty, Shihao Yang, Jiecheng Lu*"
paperurl: "https://openreview.net/forum?id=iH0RK8pUGh"
selected: true
excerpt: "How much can a traffic sensor learn from its neighbors? GraFT first makes a forecast from each sensor’s own history, then learns when nearby sensors can improve it."
tags: [Time Series Forecasting, Graph Neural Networks, Spatio-Temporal Forecasting]
---

A road network tells us which sensors are connected. It does not always tell us which neighbors will help predict the next change in traffic. An inaccurate graph can hurt forecasts when the model repeatedly mixes information across sensors.

GraFT first produces a complete forecast at each location. A small set of graph layers then learns how much to adjust that forecast. With the gates closed, the forecast stays exactly as it was. Across fourteen benchmarks, we found that the model made larger adjustments when the graph was informative and smaller ones when it was noisy or fragmented.
