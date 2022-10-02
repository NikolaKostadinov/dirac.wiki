## Overview

Quantum mechanics is hard! Developing a quantum simulator is even harder! It requires knowledge of advanced math and physics. Fortunately, you don't need a major in quantum physics if you want to use the engine. You need the basics. In this page we will guide you through the world of quantum mechanics. Remember: only the basics.

## What is a quantum?

Classical physics is based on the idea of *continuity*. This means that you can always subdivide an object. For example the derivative. Here is the definition of the derivative:

$$ \frac{dy(x)}{dx} = \lim_{\Delta x \to 0} \frac{y(x + \Delta x) - y(x)}{\Delta x} $$

Lets say that we choose $\Delta x = 0.1$. Our derivative won't be precise. But for smaller $\Delta x$ we will *"eventually"* approach the correct value. But what does *"eventually"* mean? Lets say that every minute our $\Delta x$ gets 10 times smaller. When we will reach this *"eventually"*? 10 minutes? 1 hour? The end of time? This question makes no sense! Why? Because the number line is continuous. We can always subdivide it. There is no *"smallest"* number.

Back in the days this paradox wasn't a big deal. Science managed to make pretty accurate predictions. Until the late 19th century when the science community faced a catastrophe: the ultraviolet catastrophe to be precise. Science failed to predict the spectral radiance of black bodies. This seemed weird at the time.

The catastrophe was resolved by Max Plank. With his solution he predicted the color of the sun. How did he do that? He *quantized* light. To *quantized* something means to subdivide it to finite subparts called quanta. A quantum is an object that you cannot subdivide. For example the pixels on your screen are quanta. This little trick saved centuries of science work. We have to thank him.

## The basics of quantum state