<!--- SPDX-License-Identifier: Apache-2.0 -->

# ONNX Generative AI Working Group (WG)

The GenAI working group has concluded, and its work continues in the ONNX Operators SIG. The recurring WG meetings have ended. To participate in GenAI discussions, join the [Operators SIG meetings](https://github.com/onnx/sigs/tree/main/operators#sig-meeting-info).

This directory preserves the group's [meeting notes](meetings/), [GenAI interfaces](genai-interfaces/), and the link to its [Slack discussions](https://lfaifoundation.slack.com/archives/C08MERYU84T).

## Objective

The working group formed to expand ONNX support for generative AI, as discussed in the [April 2, 2025 steering committee meeting](https://github.com/onnx/steering-committee/blob/main/meeting-notes/2025/20250402.md#growing-onnx-with-evolving-needs). Its scope included ONNX functions and operators as well as generative AI pipelines.

### ONNX Functions and Operators

- Propose new decomposable ONNX functions
- New Metadata required to describe device specific graphs or Function groupings.
- Reference implementations for the proposed ONNX functions
- Standardize popular GenAI operations in ONNX to reduce the usage of contrib ops
- Define methods/scripts for converting existing models to leverage newly defined ONNX operators and functions
- Ensure that the framework converters are updated to export the ONNX models with newly defined operators 

### Generative AI Pipelines

- Define GenAI pipelines for end-to-end execution of GenAI ONNX models
- Standardize high-level APIs that can be integrated into applications for usages like text generation, image generation
- Define interfaces for vendors to plug in their optimized implementations for GenAI pipelines
- Define pipeline constructs to enable seamless development of new pipelines
- Provide pipeline optimizations including decoding strategies, kv cache management, efficient parallelism and batching techniques 
- Explore constructs needed for building Agentic and reasoning workflows

## Former WG leads

* Yamini Nimmagadda (Intel)
* Javier E Martinez (Intel)
* Ganesan Ramalingam (Microsoft)
