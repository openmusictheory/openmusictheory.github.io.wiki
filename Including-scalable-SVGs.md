Here's the code I'm using for including scalable SVGs with a PNG fallback for browser support:

<xmp><img src="Graphics/filename.svg" onerror="this.src='Graphics/filename.svg.png'"></xmp>