# Gordon Surface Misalignment in `ocp_gordon`

This wiki page addresses the issue of small misalignments that can occur when generating Gordon surfaces using the `ocp_gordon` project, particularly at the boundaries of adjacent surfaces.

## Problem Description

When creating Gordon surfaces, a slight misalignment can sometimes be observed between the generated surface and its input profiles and guide curves. This issue is most noticeable at the borders, where it can lead to small gaps between adjacent surfaces, causing failures during sewing operations if a tight tolerance is used.

## Root Cause: Reparameterization Approximation

The Gordon surface algorithm requires all input profiles and guide curves to form an iso-parametric network. If the provided input curves do not meet this requirement, a reparameterization process is initiated to convert them into iso-parametric curves. This reparameterization is an approximation process, meaning the resulting curves may deviate slightly from the original input curves.

Currently, the reparameterization process utilizes B-spline curves of degree 3 with over 100 control points to approximate the input. While generally effective, this approximation can introduce residue errors.

## Scenarios Leading to Significant Misalignment

Several factors can exacerbate the misalignment:

1.  **Complex B-spline Input Curves:** When the input is a highly complex B-spline curve (e.g., a degree-10 B-spline with 300 control points, often resulting from projecting a curve onto a complex surface), the reparameterization process may struggle to achieve a high degree of accuracy, leading to larger residue errors.
2.  **Circular or Elliptical Curves:** The current Gordon surface algorithm primarily handles non-rational B-splines. Accurately representing circles or ellipses with non-rational B-splines is inherently challenging. For instance, achieving an error of 1.3e-7 mm for a 200 mm diameter circle typically requires a degree-5 B-spline with 99 control points. Consequently, the reparameterization process for such inputs can introduce significant errors.

## Strategies to Mitigate Misalignment

To minimize or avoid misalignment issues, consider the following approaches:

1.  **Utilize Iso-Parametric Input Curves:** If the input profiles and guide curves are already iso-parametric, the `ocp_gordon` algorithm will detect this and bypass the reparameterization step. In such cases, the generated Gordon surface will perfectly align with the input curves. For example, a network with only two profiles and two guides is inherently iso-parametric.
2.  **Derive Adjacent Surfaces from Existing Edges:** Create the initial Gordon surface, and then use its edges as input for generating adjacent surfaces. If the adjacent surface is relatively simple (e.g., a sweeping surface or another Gordon surface created with iso-parametric inputs), this method ensures a seamless connection without gaps.
3.  **Employ Simpler Input Curves:** Opt for simpler input curves, such as basic non-rational B-splines, instead of complex geometries like circles, ellipses, or highly intricate projected curves.
4.  **Adjust Sewing Tolerance:** When sewing adjacent surfaces, consider increasing the sewing tolerance in OpenCASCADE's `BRepBuilderAPI_Sewing()` function. The default tolerance is 1e-6. A slightly larger value might be acceptable if it does not negatively impact the visual quality of the design.

