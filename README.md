<div align="center">

# GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars

[Shuling Zhao](https://shaelynz.github.io/)<sup>1,2</sup> &emsp; Andrew Hung<sup>1</sup> &emsp; [Boyao Zhou](https://yaourtb.github.io/)<sup>2</sup> &emsp; [Dan Xu](https://www.danxurgb.net/)<sup>1</sup>


<sup>1</sup>The Hong Kong University of Science and Technology <br>
<sup>2</sup>Ant Group


<a href='https://shaelynz.github.io/gaublend/'><img src='https://img.shields.io/badge/Project-Page-green.svg'></a> 
<a href=''><img src='https://img.shields.io/badge/Paper-arXiv-red'></a>

<b>TL;DR</b>: From a single source image, GauBlend generates a canonical Gaussian avatar with a dynamic appearance blending basis via one-step diffusion. The basis can be efficient blended with driving expressions, enabling natural animation at 114 FPS.

<img src="assets/teaser.gif"  width="100%"/>

### Method
<img src="assets/framework.jpg"  width="100%"/>
</b> Given a source image, (a) <b>Canonical Avatar Diffusion Model (CADM)</b> uses it as the image condition, along with camera-view, head-pose, and expression maps for the source image and 3DMM motions for the noisy images as additional conditions. It directly generates a UV-space canonical Gaussian avatar with a dynamic Gaussian blending basis at each timestep, which is then animated and rendered to denoise the images during training. (b) During animation, <b>Dynamic Gaussian Basis Blending (DGBB)</b> uses a driving expression code to transform the canonical representation into an animated avatar with expression-dependent appearance, which can then be rendered into an output image under a given camera pose.
</div>

<!-- ## Updates
- **`2026/11/28`**: We released this repo. -->

<!-- ## Code
Coming soon. Please stay tuned. -->

## Citation
```
@article{zhao2026gaublend,
  title={GauBlend: Dynamic Gaussian Blending Bases via One-Step Diffusion for One-Shot Animatable Head Avatars},
  author={Zhao, Shuling and Hung, Andrew and Zhou, Boyao and Xu, Dan},
  journal={arXiv preprint arXiv:xxxx.xxxxx},
  year={2026}
}
```

## Contact
If you have any question or collaboration needs, please email `szhaoax@connect.ust.hk`.
