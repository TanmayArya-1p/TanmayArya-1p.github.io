---
layout: page
# Index page
---

<h1> Hi, I'm <b>Tanmay Arya</b>. <br>
<h4>I'm currently doing a CS undergrad at IIT Roorkee.</h4> </h1>
<html>
<video
  id="bg-video"
  autoplay
  muted
  loop
  playsinline
>
  <source src="./assets/vid/fluid1.mp4" type="video/mp4">
</video>

<style>
  #bg-video {
    position: fixed;
    top: 0;
    left: 0;
    width: 150vw;
    height: 150vh;
    object-fit: cover;
    z-index: -1;
    opacity: 0.08;          
    pointer-events: none; 
  }

  #bg-video video {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

footer, header {
  background: transparent !important;
}
</style>

<script>
  const v = document.getElementById("bg-video");
  v.playbackRate = 2;
</script>
</html>

## About Me

My interests keep changing, but I have a soft spot for Systems Programming and DevOps.
I like to learn about how computers work, and I enjoy crafting good software.

I primarily like programming in <span style="color: #00599C;">**C++**</span>, <span style="color: #CE412B;">**Rust**</span>, <span style="color: #00ADD8;">**Golang**</span>, and <span style="color: #3776AB;">**Python**</span>.

I also build and maintain [VortexDB](https://github.com/sdslabs/VortexDB) at [SDSLabs](https://sdslabs.co).

I'm an avid homelabber and I like to own the things I use.

***BTW the background of this page is a [smoke simulation I wrote.](https://github.com/TanmayArya-1p/fluidsim-cpp)***

## Contact Me

You can find me on [GitHub](https://github.com/TanmayArya-1p) and [Codeberg](https://codeberg.org/TanmayArya-1p).
You can also reach out to me by email at [tanmay[at]onetincan[dot]me](mailto:tanmay@onetincan.me) or [tanmayarya2018[at]gmail[dot]com](mailto:tanmayarya2018@gmail.com) *(Primary)*

If all else fails then you can contact me on [Signal](https://signal.me/#eu/1pWMAtPH8gFirUgWn5QQu57NNG9zHFdoGmKZ6cX952v9Tp2EaOpMU7TJAC4huU-Y)

## Open Source Work

I like to contribute to open source projects, mostly through small fixes but I occasianally ***try*** on bigger ones as well.

Here is a list of my completed and ongoing contributions to open source projects:

- [Validate target Source Paths in the Cargo build system.](https://github.com/rust-lang/cargo/pull/16338)

- [Display lockfile path when Cargo blocks on a build.](https://github.com/rust-lang/cargo/pull/16491)

- [Improve clippy lints for lossless casts.](https://github.com/rust-lang/rust-clippy/pull/16496)

- [Fix bug in cargo's parsing of `know_hosts` file that doesn't behave like OpenSSH.](https://github.com/rust-lang/cargo/pull/16596)

- [Add target validation in `cargo clean` to prevent deletions of files](https://github.com/rust-lang/cargo/pull/16712)

- [Add target validation in `cargo clean` to prevent accidental deletions of unrelated directories](https://github.com/rust-lang/cargo/pull/16765)

- [Found and triaged an issue related to cargo's parsing of `known_hosts`](https://github.com/rust-lang/cargo/issues/16595)

- [Triaged an issue where linkers and build runners were not being resolved while compiling bindeps in cargo](https://github.com/rust-lang/cargo/issues/16719#issuecomment-4064584318)

- [Triaged an issue relating to unreadable directories when `cargo package` is used](https://github.com/rust-lang/cargo/issues/16465#issuecomment-3729384755)

- [cargo clean: do not error if explicitly specified target-dir does not exist](https://github.com/rust-lang/cargo/pull/16934)

**Currently taking a break from open source contributions because of the onslaught of AI generated code.**


## Hosted Services You Might Find Useful

- [iitr-ics](https://onetincan.me/iitr-ics) - Parse out and host an ICal file for the IIT Roorkee Timetable.
- [CPSched API](https://onetincan.me/CPsched) - An API && Android App && ICal to fetch upcoming CP contests from various platforms.

**PS: Kittens will die if you abuse these services.**


### Talks I have given can be found [here](https://onetincan.me/talks/).


## A reward for scrolling this far!
Thank you for taking the time to acknowledge my existence. I hope you found something interesting on this page.
As a reward, here's a random xkcd comic just for you.

<img src="https://random-xkcder.vercel.app/" title="xkcd" alt="Please Refresh if the comic isn't showing up">

***FYI: my domain keeps changing, so if you find that the any of the links on this page are broken, please let me know!***
