---
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      username: me
      text: ''
      headings:
        about: 'Profile'
        education: 'Experience'
        interests: ''
    design:
      background:
        gradient_mesh:
          enable: true
      name:
        size: md
      avatar:
        size: medium
        shape: circle
  - block: collection
    id: papers
    content:
      title: Publications
      text: ''
      filters:
        folders:
          - publications
        exclude_featured: false
    design:
      view: citation
  - block: markdown
    id: code
    content:
      title: Code & Data
      text: |
        ### [Distributed Multi-View Vision-Only RSSI Estimation](https://github.com/Kim-JungBeom/distributed-multi-view-rssi-estimation)

        Official implementation of "Distributed Multi-View Vision-Only RSSI Estimation" (arXiv:2604.26738).

        `Jupyter Notebook` · `MIT License` · [Code](https://github.com/Kim-JungBeom/distributed-multi-view-rssi-estimation) · [Paper](https://arxiv.org/abs/2604.26738)

        ---

        ### [ESP32 CSI & Raspberry Pi Camera Sync Collector](https://github.com/Kim-JungBeom/esp32-csi-raspi-cam-sync-collector)

        Synchronized CSI/RSSI and Raspberry Pi RGB camera data collector using ESP32 and Raspberry Pi.

        `C` · `MIT License` · [Code](https://github.com/Kim-JungBeom/esp32-csi-raspi-cam-sync-collector)
---
