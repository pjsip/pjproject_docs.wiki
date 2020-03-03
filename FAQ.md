# PJSIP FAQ
Here you can find answers to some of the most frequently asked questions about PJSIP. If you have a question not answered on this page, you can ask it on the [PJSIP mailing list](http://lists.pjsip.org/mailman/listinfo/pjsip_lists.pjsip.org). 


## General Questions

### Where can I find the latest release of PJSIP?

The latest PJSIP is always the SVN trunk version. Please find the information on how to retrieve PJSIP from SVN in the [PJSIP Download](http://www.pjsip.org/download.htm) and [Getting Started](Getting-Started) page.

### Where and how can I find documentation about PJSIP?

These are the places to look for documentations:

- ***This FAQ***
 
   Many questions are discussed in this FAQ, your questions may have been answered here.

- **Documentation (https://docs.pjsip.org)**

  This is the place for the API reference documentation, which is kept up to date with the latest release. It also contains technical articles such as footprint and performance experimentation, although these are somewhat older documentation. These days we normally put experimentation results in the Trac Wiki page (below).

- **The GitHub Wiki page (https://github.com/pjsip/pjproject/wiki)**

  This contains tutorials, how-tos, troubleshooting guides, and technical articles, and it is more up to date than the pjsip website.

- **The mailing list archive (http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/)**

  The current list archive has been running for two years (unfortunately we lost the older archive), and there have been thousands of discussions.

 

### If PJSIP is said to be small footprint, then why the source is so big?

It is common in all projects to have source distribution that is larger than the resulting build. This is because source distribution contains other things such as documentations and scripts. The source tarball of PJSIP v0.7 is significantly larger than v0.5 because in v0.7 we include third party libraries in their original form of distribution, so that they get proper attribution and for easier update, unlike in v.0.5 where we just picked the source files that we like and included them in PJSIP.

### How can I use PJSIP in my own C program?

First start with this:

 ```
#include <stdio.h>

int main()
{
   puts("Hello world!");
   return;
}
```

Then read on to the next topic below.

### I have downloaded PJSIP source codes, now what next?

First you'll need to build the sources, by following the instructions in [Getting Started](Getting-Started) page.

Then you can get yourself familiar with PJSIP features by running [pjsua](http://www.pjsip.org/pjsua.htm) application. _pjsua_ is the reference implementation of PJSIP and PJSUA-LIB. Although it doesn't have all the PJSIP features, it contains most of them, so it's quite useful. Please find _pjsua_ documentation in [pjsua Manual](http://www.pjsip.org/pjsua.htm) page. It is also good to get familiar with _pjsua_ since if you'll ever get any problems with PJSIP, most likely we will ask to reproduce it with _pjsua_, to determine whether the problem is PJSIP problem or the problem with the implementation. So please try this out. You may even be able to impress your mates by doing SIP calls, conference, IM, and presence from a command line application!

Next, I assume that you want to develop some sort of SIP applications, yes?

At this point, you'll need to decide which API abstractions to use. If building client applications, [PJSUA-LIB API](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB.htm) may be the better option to use, since this library has easy to use but yet powerful API. On the other hand, since it's a high level API, it may not provide all the flexibilities that are required by the application. Nor the [#pjsua-lib-perf performance], perhaps. Or it may just contain too many features! In this case, perhaps using [PJSIP](http://www.pjsip.org/pjsip/docs/html/index.htm) and [PJMEDIA](http://www.pjsip.org/pjmedia/docs/html/index.htm) directly would be a better option. They will be "slightly" more difficult to use, but they will provide the utmost flexibility, performance, and size.

Then prepare the application project, by following the instructions in [Getting Started | Using PJSIP for Applications](http://www.pjsip.org/using.htm#using) documentation. The details would depend on what platform you're working on.

Then fill up the application features, by following the [Documentation](http://www.pjsip.org/docs.htm) or by looking at [PJSIP samples](http://www.pjsip.org/pjsip/docs/html/page_pjsip_samples.htm) or [PJMEDIA samples](http://www.pjsip.org/pjmedia/docs/html/page_pjmedia_samples.htm). In case you're using PJSIP and PJMEDIA directly, you can have a look at PJSUA-LIB source code for reference.

If you'll ever get into any troubles, we're ready to help in [PJSIP mailing list](http://lists.pjsip.org/mailman/listinfo/pjsip_lists.pjsip.org). So good luck then!


### It's an assertion, and not a crash

Very often we received a report that PJSIP crashes, while actually it's _just_ an assertion. This makes a big difference for us in terms of troubleshooting, since a crash means fatal bug, while an assertion just serves as a warning thus it is not as fatal.

In PJSIP, we use assertion as means to warn developers that something unexpected has happened. This may be due to some wrong assumption being made during development, some invalid values being used, or some other mistakes done by the developer. The developer can be you or me of course. The conventions that we use consistently are:
 * assertion should only be raised for unexpected errors generated locally. For errors coming from external sources (such as a malformed SIP message received from remote), it must not raise assertion, and rather a usual error handling must be performed.
 * assertion must not replace a proper error handling, thus when assertion is disabled, the program should fallback to using error handling as usual.

We use [PJ_ASSERT_RETURN()](http://www.pjsip.org/pjlib/docs/html/group__pj__assert.htm#gc98bea768b573f53432076a387864fb3) macro a lot. The idea of this macro is to raise an assertion during development so that any problems can be found and fixed early, and on the production release where the assertion is disabled, the macro will revert to error handling so that the application will not terminate unexpectedly with _Assertion failure_ error.

So yes, *you should disable assertion on the release version* of the software. This is another convention that we use.

In conclusion, please distinguish between assertion and crash when reporting a problem so that we can give the report the appropriate attention. 


### I still think there is a bug. Or at least a problem. Where can I report it?

You can report issues and problem to our [mailing list](http://lists.pjsip.org/mailman/listinfo/pjsip_lists.pjsip.org). 

### How can I apply a fix from a particular ticket?

Sometimes you see a ticket has been closed, and you want to incorporate that fix, but this fix is not yet contained in the latest release and will only be available in the next release. In this case you have two options:

*Option 1)* Switch to using the SVN version instead of release version. This is recommended for _stable_ branch, for example the 1.x branch, because a) you will then always get the latest fixes, and b) it makes it easier to sync with the latest source. The _stable_ branch should be as good as release version because changes are normally restricted to bug fixes only.

*Option 2)* Apply the ticket manually by following the steps below. Note that this may not be easy since a fix may depend on other fixes, and is probably not even feasible if the version that you have is too old.
 a. Open the Trac ticket. For example, let's open #1364
 a. Look in the *Change-History* section, and note *all* the _changesets_ that have been applied for this ticket.
    - There are two in the #1364 sample, i.e. [3743] and [3746]
    - Changeset may be shown using ''[NNN]'' or ''rNNN'' format, e.g. [3743] or r3743. They are the same.
 a. Open each changeset and download the *raw* patch by scrolling to the bottom of the changeset and click _Download in other formats --> Unified diff_.
 a. Apply *each* of the raw patch to your local pjsip copy, *in order* (low number first):
    - For example:
      ```
$ cd /path/to/your/pjsip
$ patch -p4 --dry-run < changeset_r3743.diff
      ```
    - You will need to adjust the number in "-p" option. See ''patch'' manual.
    - '''Don't forget''' to remove ''--dry-run'' option once you're happy with the patch test.
    - Don't forget to apply the remaining patches, if any.

----
## Mailing List

### I posted to the mailing list and it never shows up. What happened?

The most common cause of this problem is people subscribed to the list with one email address, then post using another. Maybe you susbcribe with your !GMail account and later post with your company account? Or maybe it should be _googlemail.com_ instead of _gmail.com_? Sometimes companies have an alias for their domain too, like _example.com_ and _example.no_. If in doubt, check the welcome mail that we sent you when subscribed, that should show which address you used.

The list only accepts posts from list subscribers, and will silently discard non-member posts indeed (we used to send rejection reply, but this was easily abused by spammers). 

----
## Compatibility

### What SIP products are compatible with PJSIP?

Basically as PJSIP is based on IETF standards (SIP, RTP/RTCP, STUN, ICE, etc.), so it should be compatible with other standard based products. We and the community are constantly using PJSIP with other open source products such as:
 - [SER](http://www.iptel.org), 
 - [OpenSER](http://www.openser.org), and
 - [Asterisk](http://www.asterisk.org). 

We have also heard people successfully done interoperability tests with commercial SIP servers or phones, and we try to attend [Sipit](http://www.sipit.net) regularly. But we don't specificly maintain list of these products, for now. Basically the principle stays the same, as long as they follow the standards, we are confident that PJSIP should be able to communicate with them.


----
## Licensing Questions

### Why is PJSIP licensed as GPL, and not (LGPL|MPL|BSD|choose your OSS license here)?

Basically we agree with FSF on this issue. Quoting the [GPL FAQ](http://www.gnu.org/licenses/gpl-faq.html):

[Why should I use the GNU GPL rather than other free software licenses?](http://www.gnu.org/licenses/gpl-faq.html#WhyUseGPL)
 _Using the GNU GPL will require that all the [released improved versions](http://www.gnu.org/philosophy/pragmatic.html) be free software. This means you can avoid the risk of having to compete with a proprietary modified version of your own work._

We don't want people to take PJSIP, mess it up (erm, improve it), and keep the improvements as proprietary code. On the contrary, we want everybody to enjoy PJSIP and all its improvements, and the only way to make sure of this is by releasing PJSIP as GPL. Sure this still leaves some debate over why not use, say LGPL, but I guess this page is probably too short to cover that. Our stand on LGPL is explained much better [here](http://www.fsf.org/licensing/licenses/why-not-lgpl.html).


### What about the "viral" nature of the GPL?

People often think that using GPL-ed software means that other software linked with the GPL software have to be GPL too, hence GPL is considered as viral. *That is not exactly true*. Don't forget that GPL *is compatible* with many other free software licenses, including:
 - Public domain
 - [Berkeley Database License](http://www.gnu.org/licenses/info/Sleepycat.html), 
 - [eCos license version 2.0](http://www.gnu.org/licenses/ecos-license.html), 
 - [Modified BSD license](http://www.xfree86.org/3.3.6/COPYRIGHT2.html#5) (the original BSD license modified by removal of the advertising clause, sometimes is referred to as the 3-clause BSD license), 
 - [Expat License](http://www.jclark.com/xml/copying.txt), 
 - [FreeBSD license](http://www.freebsd.org/copyright/freebsd-license.html), 
 - [X11 License](http://www.xfree86.org/3.3.6/COPYRIGHT2.html#3), and of course, 
 - [GNU LGPL](http://www.gnu.org/licenses/lgpl.html).

And don't forget that the PJSIP license is GPLv2 *or later*, which means one can use PJSIP under GPLv3, which is compatible with even more licenses such as:
 - [Apache License Version 2.0](http://www.apache.org/licenses/LICENSE-2.0) and 
 - [Microsoft Public License (Ms-PL)](http://www.microsoft.com/resources/sharedsource/licensingbasics/publiclicense.mspx).

For more complete list of licenses that are compatible with GPL, please see http://www.gnu.org/licenses/license-list.html.

In addition, we specifically allow linking PJSIP with some open source third party libraries, as they are listed in [Third Party Software](http://www.pjsip.org/licensing.htm) page.



### Can I develop closed source products with PJSIP?

It depends. We use the standard GPL v2 or later for PJSIP, and GPL does allow using GPL-ed code for closed source development, *as long as the resulting product is not redistributed* (for example, it is only used for internal purpose). Please see [GPL FAQ](http://www.gnu.org/licenses/gpl-faq.html) for more information about what can/can't be done with GPL software.

Alternatively, we can discuss [alternative licensing for PJSIP](http://www.teluu.com/licensing/).


### What are the licensing requirements of the third party libraries used by PJSIP?

Apart from the licensing requirements of PJSIP, please be aware that some third party libraries used by PJSIP put additional requirements to the end product (that is, the application using PJSIP), please check [Third Party Software](http://www.pjsip.org/licensing.htm#third) for detail info.


----

## Build and Installation Issues

Please check the [Getting Started](Getting-Started) page, look for the appropriate section.

### I'm getting "Unable to open DSound.h error", please help!

Please check the [Getting Started](Getting-Started) page, in particular with setting paths of DirectX SDK.

### I'm getting "*** missing separator.  Stop." error when running make

If `make` stops when processing one of the dependency file (the `.depend` file) with *missing separator* error similar to this:

```
    .pjlib-arm-apple-darwin9.depend:1: *** missing separator.  Stop.
    make: *** [pjlib] Error 2
```

This happens because of corrupt dependency file, probably because `make dep` stopped or was stopped abruptly previously. The solution is either to delete the offending file manually or to run *`make distclean`* to clean everything. Either case, you'd have to run `make dep` again to rebuild the dependency.


### How do I build the libraries as Dynamic Link Library (DLL)?

In general, we don't provide DLL projects for Windows, but please see [Building Dynamic Link Libraries](http://www.pjsip.org/pjlib/docs/html/group__pj__dll__target.htm) page in PJLIB documentation on how to build these DLL yourself.

### Configuration macros are not set properly by configure script

Q: After running `./configure` script successfully, `make` returns this error:
 ```
 ..
 ../../pjlib/include/pj/config.h:1006:4: error: #error 
 "PJ_HAS_HIGH_RES_TIMER is not defined!"
 ../../pjlib/include/pj/config.h:1022:4: error: #error 
 "PJ_EMULATE_RWMUTEX should be defined in compat/os_xx.h"
 ..
```
 
 And upon inspecting `pjlib/include/pj/compat/os_auto.h`, all macros are undefined:
 ```
 ...
 /* Canonical OS name */
 /* #undef PJ_OS_NAME */
 
 /* Legacy macros */
 /* #undef PJ_WIN32 */
 /* #undef PJ_WIN32_WINNT */
 ...
```

 However `config.log` shows that these macros have been resolved properly:
 ```
 ..
 ## ----------- ##
 ## confdefs.h. ##
 ## ----------- ##

 #define HAVE_INTTYPES_H 1
 #define HAVE_LIBM 1
 #define HAVE_LIBNSL 1
 #define HAVE_LIBPTHREAD 1
```

A: According to this discussion entitled [Error in configuring SVN version, on Linux, i686](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-May/002915.html) on pjsip mailing list, this was caused by incorrect CRLF line endings in the `pjlib/include/pj/compat/os_auto.h.in` file, causing `sed` to fail. If you're working on Linux, make sure that you use the `.tar.gz` tarball rather than the `.zip` file since both have different CRLF formatting. Also don't copy files which are checked out on Windows to Linux, since files checked out on Windows will have CRLF endings. And be careful when transferring/editing source files between your Linux and a Windows machine, when you edit a file on Windows the CRLF endings may be set to CRLF too.


----

## Integration Issues

Please see this article: *[Integrating Third Party Media Stack with PJSIP](3rd_Party_Media)*


### What platforms are PJSIP known to run on?

PJSIP runs on many platforms, embedded or non-embedded. Please see the platforms list that it currently supports in [Platform features](http://www.pjsip.org/sip_media_features.htm#platforms) page. Apart from the platforms that we maintain ourselves, the community have also been constantly finding new platforms that PJSIP can run on, for example on [Nintendo DS](http://libw11.free.fr/) (a cool project by Samuel Vinson), and also on various platforms based on uC-Linux and ARM processor.


### How can I port PJSIP to platform XYZ?

PJSIP has been designed for ultra-portability, and we have ported PJSIP to exotic platform such as Symbian (long time ago, PJSIP has also been ported to Linux kernel). People even have ported PJSIP to even more exotic platforms such as [Nintendo DS](http://libw11.free.fr/) (ported by Samuel Vinson) and Texas Instrument (TI) DSP. So there is a good chance that PJSIP will be _port_-able to your platform.

Please start from the [Porting](http://www.pjsip.org/porting.htm) page. For additional information, there is also information on porting [PJSIP to Symbian](http://www.pjsip.org/sip_symbian.htm), to emphasize that even on difficult platform like this, PJSIP is still _port_-able.


### How can I implement my own audio device?

There are two steps required:
 1. develop your audio device implementation. You can use the `nullsound.c` as your template, and existing sound device backend sources as reference.
 1. integrate your impplementation into the build system, by following [this guideline](External_Sound_Device).

### How can I disable multi-threading throughout the libraries?

Below are some information about where threads are used in the libraries in most platforms except Symbian^1)^:
 - the worker thread(s) for signaling (i.e. SIP and pjnath including STUN, TURN, ICE, etc.) created by PJSUA-LIB according to `pjsua_config.thread_cnt` setting (default is 1).
 - the worker thread(s) for polling incoming RTP/RTCP packets, created by `pjsua_media_config.thread_cnt` setting (default is 1)
 - sound device's worker thread(s) which drives the audio flow. Each sound device implementation has its own threading strategy, and usually it will create at least one thread.
 - worker thread(s) to drive video flows (such as from capture device to encoder, and from decoder to renderer).

Below are the strategies to disable multithreading:
 1. Use the following settings to disable PJSUA-LIB worker threads:
 ```
  pjsua_config cfg;
  pjsua_media_config med_cfg;

  pjsua_config_default(&cfg);
  cfg.thread_cnt = 0;

  pjsua_media_config_default(&med_cfg);
  med_cfg.thread_cnt = 0;
  med_cfg.has_ioqueue = PJ_FALSE;

  ..
  pjsua_init(&cfg, .. &med_cfg);
```
 Once PJSUA-LIB worker threads have been disabled as above, remember that you'd have to poll for events timely and periodically by calling `pjsua_handle_events()`. 
 2. Currently the only way to disable threading in the sound device is by using sound device implementation that doesn't use threading.
 3. And currently threading is needed for video, thus you need to disable video if you want to disable multithreading. Set `PJMEDIA_HAS_VIDEO` to 0 in `config_site.h`.
 4. Lastly, we can now disable threading altogether at compile time, by setting `PJ_HAS_THREADS` to 0  in `config_site.h`.

Note:
 ^1)^ multithreading is not used by pjsip in Symbian

----

## Audio Questions

### I'm having problems with no/poor audio (quality), please help!

We have created a Wiki page dedicated for troubleshooting all sorts of audio problems, please follow the instructions in [Troubleshooting Sound Problems wiki](sound-problems). If this does not solve your problem, please consult the [PJSIP mailing list](http://lists.pjsip.org/mailman/listinfo/pjsip_lists.pjsip.org).

### I'm having problems with echo, please help

Please see above.

### How can I reduce audio latency?

The end to end audio latency consists of the following components:
 1. The latency of the sound capture.
 1. Codec latency on both sender and receiver.
 1. Other algorithmic latency (such as AEC or sample rate conversion).
 1. Network latency.
 1. Jitter buffering on the receiver end.
 1. The latency of the sound playback.

On typical PC, normally it's the sound device and jitter buffer that contribute the most latency, so this article will try to present how to optimize these settings. Codec latency is determined by the codec algorithm and its `ptime`, but normally it shouldn't add too much latency; maybe around 20 to 30 ms. The default resampling algorithm in PJMEDIA adds about 5 ms latency. I have no idea about AEC latency. Network latency, well, we can't do anything about it.

#### Use Audio Switchboard
If you don't need conferencing, you may want to consider replacing the conference bridge with the [audio switchboard](switchboard) which does very minimum buffering to the audio. You will loose conferencing feature, but as a bonus this will lower CPU usage too. 

To use the audio switchboard, declare this in your `config_site.h`:

```
 #define PJMEDIA_CONF_USE_SWITCH_BOARD 1
```

#### Choosing lower audio frame length
 Older pjsip::
 Ticket #393 (release 0.7.1) added a new media setting `pjsua_media_config.audio_frame_ptime`, or in older PJSUA-LIB, this setting is hard-coded in `PTIME` macro in `pjsua_media.c`. This setting specifies the length of audio frame in milliseconds, to be set to both the sound device and to the conference bridge.

 The previous default value is 20 milliseconds, while the default value is now set to 10 milliseconds. Changing this value from 20 to 10 milliseconds will reduce sound device latency by about 100 milliseconds and end-to-end audio latency by about 200 milliseconds.

 pjsip version 0.9 and later::
 The default value is now 20ms, and changing this to 10ms will only reduce latency slightly.

#### Choose PJMEDIA_SOUND_BUFFER_COUNT carefully
 Older pjsip: ::
 The `PJMEDIA_SOUND_BUFFER_COUNT` in `pjmedia/config.h` specifies the number of audio frames in the conference bridge buffer. Larger number is better for sound stability and to accommodate sound devices that are unable to send frames in timely manner, however it would probably cause more audio delay.

 The default value was 16, and this has been changed to 6 by ticket #394 (release 0.7.1).

 pjsip version 0.9 and later: ::
 PJSIP now uses adaptive delay buffer to automatically learn the amount of buffers required to handle the burst. The semantic of PJMEDIA_SOUND_BUFFER_COUNT has been changed, and rather now it means the maximum amount of buffering that will be handled by the delay buffer. Lowering the value will not affect latency, and may cause unnecessary WSOLA processing (to discard the excessive frames because the buffer is full) and may even produce audio impairments, hence it's no longer recommended.


#### Optimizing Sound Device Latency
 Older pjsip: ::
 On Windows with PortAudio backend (the default sound driver backend), with the default setting DirectSound does have lower latency than WMME, but DirectSound has more erratic timing. This bad timing causes additional delay in the processing of packets in the jitter buffer; there can be up to 150ms delay between packet arrival time and the time when the frame is actually picked up from the jitter buffer, regardless of jitter buffer setting.

 Release 0.7.1 has been tuned to provide better latency, with providing these settings:
   - ticket #384 gives the ability for application to choose DirectSound over WMME. Default is no
   - ticket #395 adds a configuration to control the maximum buffer latency for WMME, with default value is 60 (milliseconds). For similar setting for DirectSound, application needs to set `PA_MIN_LATENCY_MSEC` environment variable.

  With default WMME backend and 60 milliseconds buffering, application should have much better latency than with using DirectSound.

 pjsip version 0.9 and later: ::
 The maximum buffer latency setting above has been deprecated, and instead we introduced two pjmedia settings to control the sound device buffer size/latency value: `PJMEDIA_SND_DEFAULT_REC_LATENCY` and `PJMEDIA_SND_DEFAULT_PLAY_LATENCY`. The default values for both settings are 100 ms. Application can also change the latency at run-time by calling `pjmedia_snd_set_latency()` *before* opening the sound device.

 Setting the latency to lower value will affect the audio stability (it will make it more sensitive to CPU disruptions), so choose the value carefully.


#### Optimizing Jitter Buffer Latency
 Older pjsip: ::
 The jitter buffer parameters are specified in `pjsua_media_config`, with the relevant fields are:
   - *jb_min_pre* - Jitter buffer minimum prefetch delay in msec. With the default settings, it will use the hard-coded value in `stream.c`, that is *60* ms.
   - *jb_max_pre* - Jitter buffer maximum prefetch delay in msec. With the default settings, it will use the hard-coded value in `stream.c`, that is *240* ms.
   - *jb_max* - Set maximum delay that can be accomodated by the jitter buffer msec. The default value is also hard-coded  in `stream.c`, that is *360* ms.

 pjsip version 0.9 and later: ::
 The jitter buffer implementation has been modified and it should reduce latency significantly. 


### How to run PJSUA without sound device?

Some PJSUA-LIB based applications do not need to interact with local sound device, thus do not need to have sound device in the deployed machine. PJSUA-LIB indeed supports running the media without sound device. With _pjsua_ application, you can run _pjsua_ without sound device with `--null-audio` option.


### How can I adjust the audio volume level?

The easiest is to adjust the audio level in the conference bridge, using:
 - [pjmedia_conf_adjust_rx_level()](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONF.htm#g8895228fdc9b7d6892320aa03b198574) and [pjmedia_conf_adjust_tx_level()](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONF.htm#gff0b554ee974c7905071f1051eeb4479), if you use PJMEDIA directly, or
 - [pjsua_conf_adjust_rx_level()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#gac62b6ef2ec5dd2f8717809548201e89) and [pjsua_conf_adjust_tx_level()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#gd828a91a6ee5d361ecb07fa818e17e41) if you use PJSUA-API.

Note that the two different APIs have different level adjustment value; PJMEDIA expects the value in integer, while PJSUA expects the value in floating point. Please see the API documentation for the details.

Another way to manage the audio level is to use the operating system specific API to adjust the audio device level directly. Currently PJMEDIA does not provide portable APIs to interact with audio device level, so please see the operating system SDK documentation for information on how to achieve this.


### I didn't hear ringing tones when I make or receive a call, why?

In general, the library would not play any tones or audio when there is an incoming call or when your outgoing call is answered with 180. You would have to generate it yourself. Sample code is provided in pjsua application.


### Outgoing RTP transmissions are not timed equally/properly. Why?

In PJMEDIA default setup, media flow is normally triggered by the _clock_ from the audio device. We made this kind of design to ensure that the audio device always gets fed whenever it needs to be fed, and also since this design would work best for DSP devices, where audio flow would be triggered by some kind of (soft) IRQs thus it should provide the best timing source for audio flow (and without needing to have multi-threading capability).

Unfortunately, not all audio devices provide good timing. Especially in PC world, and also with some uC-Linux based development boards that only support OSS, it is very common to have sound cards that can't provide reliable timing. On these platforms, audio frames will come in burst rather than one by one and spaced equally. So with 20ms _ptime_ for example, rather than having one frame every 20ms, these devices would give PJMEDIA three or four frames every 60ms or 80ms. Since RTP packets are transmitted as soon as audio frame is available from the sound card, this would cause PJMEDIA to transmit RTP packets at (what looks like) irregular interval.

In my opinion, this should be fine, as the remote endpoint should be able to accommodate this with its _jitter buffer_.

If you don't like this, and rather want PJMEDIA to transmit RTP packets at good interval, you can install a [master clock port](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__MASTER__PORT.htm) between sound device and conference bridge, so that the master port will drive the media clock instead. A master clock port uses an internal thread to drive the media flow, so it should provide better timing on most platforms.

The steps to install master port between sound device and conference bridge are as follows:
 1. Create a [splitter/combiner (splitcomb) port](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__SPLITCOMB.htm).
 1. Create a reverse phase port on the splitcomb ([pjmedia_splitcomb_create_rev_channel()](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__SPLITCOMB.htm#gc59338fd9d471a14c06b0f51c2290b68)).
 1. Create the [sound device port](http://www.pjsip.org/pjmedia/docs/html/group__PJMED__SND__PORT.htm) as usual.
 1. Connect the sound device port to the splitcomb (use [pjmedia_snd_port_connect()](http://www.pjsip.org/pjmedia/docs/html/group__PJMED__SND__PORT.htm#g046156b765a34e6c640b0534e6b21f9c)).
 1. Create a [master clock port](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__MASTER__PORT.htm), and specify the splitcomb's reverse channel as the _upstream_ port, and the [conference bridge](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONF.htm) as the _downstream_ port.
 1. Start the master port.

For example, normally we _connect_ the sound device to the conference bridge (the default setup in pjsua-lib) with the code below:

```c
void connect_conf_bridge_to_snd_dev(pj_pool_t *pool, pjmedia_port *conf)
{
    pjmedia_snd_port *snd;

    pjmedia_snd_port_create(..., &snd);
    pjmedia_snd_port_connect(snd, conf);
}
```

The change required to install master clock between sound device and conference bridge would be something like this:

```c
void connect_conf_bridge_to_snd_dev2(pj_pool_t *pool, pjmedia_port *conf)
{
    pjmedia_port *splitcomb, *rev;
    pjmedia_snd_port *snd;
    pjmedia_master_port *m;

    pjmedia_splitcomb_create(pool, CLOCK_RATE, 1, SAMPLES_PER_FRAME,
                             BITS, 0, &splitcomb);
    pjmedia_splitcomb_create_rev_channel(pool, splitcomb, 0, 0, &rev);
    
    pjmedia_snd_port_create(..., &snd);
    pjmedia_snd_port_connect(snd, splitcomb);

    pjmedia_master_port_create(pool, rev, conf, 0, &m);
    pjmedia_master_port_start(m);
}
```

(Note that with PJSUA-LIB, we can get the instance of the conference bridge by calling [pjsua_set_no_snd_dev()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#g4b6ffc203b8799f08f072d0921777161)).

With the above snippet, the irregularity of the sound device clock will be _normalized_ by the master port, so the conference bridge will be run by the _good_ clock. Of course this means some buffering is needed to compensate the _clock_ difference between the sound device and the master port, and this is what the _reverse channel_ of the _splitcomb_ is for. The _reverse channel_ can accommodate up to [PJMEDIA_SOUND_BUFFER_COUNT](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONFIG.htm#ga2e53b9eb4cb76294f95a15a2a0ef8cc) frames, so if the clock difference is larger than this, you will need to enlarge `PJMEDIA_SOUND_BUFFER_COUNT` to an acceptable value (32, for example).



### Does PJSIP support G.723 or G.729 codecs?

Yes. The PJSIP distribution contains support Intel® Integrated Performance Primitive (IPP) library, which provides the G.723.1 and G.729 codecs. Please see [Using Intel® Integrated Performance Primitive (IPP) with PJMEDIA](Intel_IPP_Codecs) on how to use this feature. 

In addition, PJSIP also supports using native codecs supported by Nokia handsets such as G.729, AMR-NB, and iLBC, via [Nokia APS-Direct](Nokia_APS_VAS_Direct) method.

If you can't or don't want to use Intel® IPP or APS-Direct, you can always create your own wrapper of course. Please see the next question on how to do this.

### How can I add new codec to PJMEDIA?

First of all, read the [Codec Framework](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CODEC.htm) documentation. Then, the easiest is to take other codec source file in `pjmedia-codec` directory, such as [gsm.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia-codec/gsm.c), and replace GSM specific function calls with the functions that are provided by your codec library.

There are two "classes" to implement:
 - The codec factory ([pjmedia_codec_factory](http://www.pjsip.org/pjmedia/docs/html/structpjmedia__codec__factory.htm)) - Codec factory will be queried by PJMEDIA to see if it can instantiate a codec instance based on a codec descriptor ([pjmedia_codec_info](http://www.pjsip.org/pjmedia/docs/html/structpjmedia__codec__info.htm)). Codec factory also provides information about what particular codecs it supports, so that PJMEDIA can list these codecs in the local SDP capability descriptor.
 - The codec itself ([pjmedia_codec](http://www.pjsip.org/pjmedia/docs/html/structpjmedia__codec.htm)) - The codec instance provides functions to parse, encode and decode audio frames. Optionally it may provide a function to recover lost frames (known as _Packet Lost Concealment_ feature, or PLC).

Once it's finished, you should end up with just two public APIs exported by the implementation: an initialization function, and a deinitialization function. The initialization function's primary task is to register the codec factory to PJMEDIA's codec manager, so that PJMEDIA knows about this new codec. While the deinitialization function is to unregister the codec factory, and to release resources, if any.

Then call the codec initialization function in the application. After this, the codec should be picked up automagically by the rest of PJMEDIA framework (that is, PJSIP should advertise the codec in outgoing SDP and negotiate it with remote's SDP, and encode/decode audio frames with the codec, if the codec is selected for the session).


### How can I manipulate audio samples directly?

In PJMEDIA, audio frames are sent back and forth between what is called [media port (pjmedia_port)](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__PORT.htm). So to be able to peek or manipulate audio frames, we need to implement our own media port.

Implementing media port should be easy. Basically we just need to implement these:
 1. Create a media port structure, _deriving_ from `pjmedia_port` structure:
```c
  struct my_media_port
  {
     pjmedia_port    base;

     // Your data goes here:
     ...
  };
```
 1. Fill in the media port information to describe the media port (like, the name, clock rate, bits per sample, etc.). Use [pjmedia_port_info_init()](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__PORT.htm#gb3259d2924c7a2243733391f6f8f0a9a) to initialize the port into.
 1. Implement `get_frame()` callback (of the _pjmedia_port_) if the media port is a source (that is, the media port feed audio frames to other media ports).
 1. Implement `put_frame()` callback (of the _pjmedia_port_) if the media port is a sink (that is, other media ports may feed audio frames to our media port).
 1. Implement `on_destroy()`, if you need to reclaim resources when the media port is destroyed.

There are many media port sample implementations in PJMEDIA.

For source only media ports, samples include:
 - [playsine.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjsip-apps/src/samples/playsine.c) from the `pjsip-apps/samples` directory.
 - [mem_player.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/mem_player.c) from pjmedia (media port to playback audio from a buffer).
 - [wav_player.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/wav_player.c) from pjmedia (media port to playback audio from WAVE file).
 - [tonegen.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/tonegen.c) from pjmedia (media port to generate sine waves/DTMF/multi-frequency tones).

For sink only media ports, samples include:
 - [mem_capture.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/mem_capture.c) from pjmedia (media port to save audio to a buffer).
 - [wav_writer.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/wav_writer.c) from pjmedia (media port to save audio to a WAVE file).

For media ports that manipulates audio and provide both sink and source callbacks:
 - [resample_port.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/resample_port.c) from pjmedia (to convert sampling rate)
 - [echo_port.c](http://www.pjsip.org/trac/browser/pjproject/trunk/pjmedia/src/pjmedia/echo_port.c) from pjmedia (the AEC)


### I always get "Bad RTP pt" error. Why?

From our experience, this can be caused by one of these:
 1. Remote endpoint has agreed to use one codec in the SDP negotiation, but it sends RTP with different codec. This had happened with some old version of a popular but not open source softphone (don't want to name it to protect the innocent). When this happens, the "Bad RTP pt" error message will be printed continuously in the log or screen (basically for every RTP packet!). The remedy in this case was to upgrade that softphone to a new version.
 1. Remote endpoint is sending a comfort noise packet. When this happens, the error message is not printed as often as the other case (maybe once in every few seconds).

When you encounter this problem, and if upgrading the softphone doesn't solve the problem, you can report this to PJSIP mailing list. When reporting, please include the error log and the complete INVITE message and the 200/OK response (containing the SDP), so that we can analyze which endpoint is behaving badly.

### How can I use multiple sound devices simultaneously?

You can use multiple audio devices simultaneously with PJSUA-LIB. The first sound device is managed by PJSUA-LIB as usual, and you access it as slot !#0 in the conference bridge. The following steps describe how to open and use the second and subsequent sound devices in your application:
 1. Create a [sound device port](http://www.pjsip.org/pjmedia/docs/html/group__PJMED__SND__PORT.htm) for the sound device you want to use.
 ```
pjmedia_snd_port *sndport;
pj_status_t status;

status = pjmedia_snd_port_create(..., &sndport);
```
 2. Create a [splitter/combiner](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__SPLITCOMB.htm) port.
 ```
pjmedia_port *splitcomb;

status = pjmedia_splitcomb_create(..., &splitcomb);
```
 3. Create a _reverse channel_ from the splitcomb.
 ```
pjmedia_port *revch;

status = pjmedia_splitcomb_create_rev_channel(pool, splitcomb, 0, 0, &revch);
```
 4. Register the reverse channel above to the conference bridge.
 ```
int slot;

status = pjsua_conf_add_port(pool, revch, &slot);
```
 5. Connect the sound device port to the splitcomb.
 ```
status = pjmedia_snd_port_connect(sndport, splitcomb);
```

After these, you can use the sound device (that you open in step 1 above) by using the slot number (step 4) just as you would with other media ports. For example, to play a media to the sound device, just connect (with _pjsua_conf_connect()_) the slot number of that media to the slot number of the sound device, and vice versa.

### How can I use the sound device in stereo?

There are two options for this, and each will be explained below.

The first option is to configure PJSUA-LIB's media to stereo (or in fact any number of channels greater than 1), by setting `pjsua_media_config.channel_count` to 2 (or greater). This is what the *`--stereo`* option in [pjsua](http://www.pjsip.org/pjsua.htm) does. With this, both the main sound device and the conference bridge will be opened in stereo mode. You may register mono or stereo media ports to the conference bridge; stereo media ports will be played back in stereo, while mono media ports will have the media duplicated to the right channel.

The approach above is useful to playback/capture stereo media. However, it's difficult to control over what's playing on the left or right channel of the audio device, as you would have to use splitcomb to manually combine mono media ports into stereo. 

The second option is to configure PJSUA-LIB's media to mono, as usual, but to open the sound device in stereo. Connect the left channel of the sound device to conference bridge slot !#0, and the right channel to slot !#1 (for example). You will then be able to control what is played to left or right channel by connecting the media to the appropriate slot number of the sound device channel.

See *`stereo_demo()`* function in `pjsua_app.c` for a sample code.

The second option has some drawbacks though. First, despite the fact that the sound device is opened in stereo, you will not be able to playback stereo media in stereo, since the conference bridge is instantiated in mono, hence it will convert the stereo media ports into mono when it's connected to the bridge. And second, since you manage the sound device manually, it won't be opened/closed automatically by PJSUA-LIB as it would normally.

### How can I support new audio device that is plugged-in after the application is running?

PJSIP currently does not support hot-plugging of audio devices while the application is running. Hot-plugging can be supported in the application though. To support this, the app would need to capture the hot-plug event and reinitialize the audio subsytem once the event is detected.

First you need to detect that new sound device has been inserted into the system. The methods vary, and it is outside the scope of PJSIP (for now). For Windows XP for example, you can follow the generic hardware detection procedure in http://www.codeproject.com/KB/system/HwDetect.aspx, replacing the device interface class ID with audio device interface below (you can use any of it): 
```
    GUID = { 0x65E8773D, 0x8F56, 0x11D0, {0xA3, 0xB9, 0x00, 0xA0, 0xC9, 0x22, 0x31, 0x96} },
    //{ 0x65E8773E, 0x8F56, 0x11D0, {0xA3, 0xB9, 0x00, 0xA0, 0xC9, 0x22, 0x31, 0x96} },
    //{ 0x6994AD04, 0x93EF, 0x11D0, {0xA3, 0xCC, 0x00, 0xA0, 0xC9, 0x22, 0x31, 0x96} }
```

Once a device change event is detected, call `pjmedia_aud_dev_refresh()` to cause PJMEDIA to refresh its sound device list. While the API says that it won't affect active audio device, it's better to do this when the sound device is not being opened. One way to do this is to call `pjsua_set_no_snd_dev()` to forcefully close the currently opened sound device (if any). Once the reinitialization is complete, you can tell PJSIP to manage the sound device again by calling `pjsua_set_snd_dev()`. Be careful that the sound device indexes may have changed now after the refresh.

----

## Security Related Questions

### Does PJSIP Support TLS?

Yes, PJSIP supports TLS since long time ago. For a little bit more information, please see [Configuring and Using PJSIP with TLS](TLS) page.

### How Can I Use TLS with PJSIP/pjsua

Please see [Configuring and Using PJSIP with TLS](TLS) page.

### Does PJSIP Support Secure Media such as SRTP or ZRTP?

PJSIP supports SRTP since version 0.9, please see [SRTP Support in PJSIP](SRTP) page for more info.

[ZORG](http://www.zrtp.org/) provides a patch to integrate their ZRTP implementation to PJSIP.

Also [ZRTP4J](https://github.com/wernerd/ZRTP4PJ#readme) integrates GNU ZRTP with pjsip.

Integrating other media security mechanisms may be done by implementing media transport _adapter_ (this is also [how the SRTP is implemented](SRTP#ImplementationNotes)).


----

## DTMF/Tone Related Questions

### Why does PJSIP refuse to send DTMF to remote?

PJSIP will only send RFC 2833 DTMF to remote if remote has indicated its capability to accept RFC 2833 events in its SDP. This is done by putting this line in the SDP:

```
a=rtpmap:101 telephone-event/8000
```

Without receiving this capability indication, PJSIP will refuse to send RFC 2833 event, and a call to `pjsua_call_dial_dtmf()` or `pjmedia_session_dial_dtmf()` or `pjmedia_stream_dial_dtmf()` will return error code [PJMEDIA_RTP_EREMNORFC2833](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__ERRNO.htm#g043502be6c0961209feade822cdd79b7). In this case, you can send the [#inband-dtmf DTMF tone inband] instead (see below).


### How can I send inband DTMF tones?

It's quite easy with [PJSUA-LIB](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB.htm) API:
 1. Once the call is established, create an instance of [Tone Generator](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__MF__DTMF__TONE__GENERATOR.htm).
 1. Register this tone generator to pjsua's conference bridge, by calling [pjsua_conf_add_port()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#g833528c1019f4ab5c8fb216b4b5f788b).
 1. _Connect_ the tone generator to the call, with [pjsua_conf_connect()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#g3451304d677e013130dfb9e6b37e3ee6).
 1. Now instruct the tone generator to _play_ some DTMF digits ([pjmedia_tonegen_play_digits()](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__MF__DTMF__TONE__GENERATOR.htm#gf7920b73983e1e09dfe883cbdd2861ae)). The digits then will be streamed to the call, and remote endpoint should receive the DTMF tone inband.

Here is a snippet to do it:

```c
struct my_call_data
{
   pj_pool_t          *pool;
   pjmedia_port       *tonegen;
   pjsua_conf_port_id  toneslot;
};

struct my_call_data *call_init_tonegen(pjsua_call_id call_id)
{
  pj_pool_t *pool;
  struct my_call_data *cd;
  pjsua_call_info ci;

  pool = pjsua_pool_create("mycall", 512, 512);
  cd = PJ_POOL_ZALLOC_T(pool, struct my_call_data);
  cd->pool = pool;

  pjmedia_tonegen_create(cd->pool, 8000, 1, 160, 16, 0, &cd->tonegen);
  pjsua_conf_add_port(cd->pool, cd->tonegen, &cd->toneslot);

  pjsua_call_get_info(call_id, &ci);
  pjsua_conf_connect(cd->toneslot, ci.conf_slot);

  pjsua_call_set_user_data(call_id, (void*) cd);

  return cd;
}

void call_play_digit(pjsua_call_id call_id, const char *digits)
{
  pjmedia_tone_digit d[[16]];
  unsigned i, count = strlen(digits);
  struct my_call_data *cd;

  cd = (struct my_call_data*) pjsua_call_get_user_data(call_id);
  if (!cd)
     cd = call_init_tonegen(call_id);

  if (count > PJ_ARRAY_SIZE(d))
    count = PJ_ARRAY_SIZE(d);

  pj_bzero(d, sizeof(d));
  for (i=0; i<count; ++i) {
    d[i].digit = digits[i];
    d[i].on_msec = 100;
    d[i].off_msec = 200;
    d[i].volume = 0;
  }

  pjmedia_tonegen_play_digits(cd->tonegen, count, d, 0);
}

void call_deinit_tonegen(pjsua_call_id call_id)
{
  struct my_call_data *cd;

  cd = (struct my_call_data*) pjsua_call_get_user_data(call_id);
  if (!cd)
     return;

  pjsua_conf_remove_port(cd->toneslot);
  pjmedia_port_destroy(cd->tonegen);
  pj_pool_release(cd->pool);

  pjsua_call_set_user_data(call_id, NULL);
}
```

Since we're allocating resources for the call, these resources must be released once the call is disconnected. We should do this in `on_call_state()` callback:

```c
static void on_call_state(pjsua_call_id call_id, pjsip_event *e)
{
   pjsua_call_info call_info;

   pjsua_call_get_info(call_id, &call_info);

   if (call_info.state == PJSIP_INV_STATE_DISCONNECTED) {
      call_deinit_tonegen(call_id);
   }
}
```

With the above snippet, we just need to call *call_play_digit()* every time we need to send inband DTMF digit. 

### How Can I Detect Inband Tone

Currently PJMEDIA lacks built-in tone detection routine. But if you you have the routine, it shouldn't be straightforward to integrate it to the framework:
 1. First, you need to wrap your routine as [pjmedia_port](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__PORT.htm) so that it can be plugged to the media framework. Your implementation would be similar to [WAV writer](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__FILE__REC.htm) media port ([source:pjproject/trunk/pjmedia/src/pjmedia/wav_writer.c pjmedia/wav_writer.c]), but instead of writing to WAV file, it would monitor the audio signal for tone and call some callback when a tone is detected.
 1. Once you have the tone detector media port implementation, you can just add this media port to the conference bridge with [pjsua_conf_add_port()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#g833528c1019f4ab5c8fb216b4b5f788b), and connect the audio source to your tone detector.


### How Can I Send DTMF INFO Method?

Please see the section on [#info-method sending INFO request with PJSUA-LIB].

----

## Video Questions


### How can I add video support in PJSIP?

*Update:* Video support is planned to appear in version 2.0!

Since video stream is independent from audio stream, the simplest "integration" would be to not integrate video with pjmedia at all. In other words, the application would have to manage everything related to video (capture, render, codec, and RTP)  by itself, separate from audio stream which is managed by pjmedia. Maybe you can use the media transports supplied by pjmedia, and the RTP module to pack/unpack RTP packets, to help you up a little bit, but apart from these, basically you'll have to do everything on your own.

Also some processing needs to be done on the SDP to support video. So basically, for outgoing SDP, application has to add video information in the SDP after the SDP is created, and it has to parse video related information in the incoming SDP by itself.

And perhaps if synchronization between audio and video is needed, the application then will need to peek the RTP packet coming to the audio stream. This can be done perhaps by modifying the media transport, or by installing media transport _adapter_ as described in [#srtp secure media] question above.

----

## SIP Questions

### Does PJSIP support RFC XYZ?

The best way is to look at the [PJSIP Features](http://www.pjsip.org/sip_media_features.htm) page and see if that particular feature is supported by PJSIP.

### I'm having problem with calling XYZ, please help!

Please report the problem to [PJSIP mailing list](http://lists.pjsip.org/mailman/listinfo/pjsip_lists.pjsip.org). Please provide the following information:
 1. First thing first, *always always* mention the exact PJSIP version that you use, so that we can trace the problem to the particular version.
 1. Please describe in detail what are you trying to accomplish and how do you configure your equipments (for example, do you use proxy? What kind of proxy? In NAT environments?).
 1. It would be best to try to reproduce the problem with [pjsua](http://www.pjsip.org/pjsua.htm), so that we can also try to reproduce your problem.
 1. In any case, please provide the complete log file. If you use _pjsua_, you can configure it to write log file with `--log-file` option. If you use your own application that is based on _pjsua-lib_, you can write the log by setting `pjsua_logging_config.log_filename` field.


### How can I use TCP transport to send/receive SIP messages?

Please see [[Using_SIP_TCP]]

### I cannot login/REGISTER to my server. It complains about authentication error.

Most likely this is caused by wrong credential in the configuration. The remedy depends on what error was reported by PJSIP.

For [PJSIP_ENOCREDENTIAL](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__CORE__ERRNO.htm#ga13bf24296c19bece7c0c9af051f89db) error:
 - This error is caused by the realm specified in the credential doesn't match the realm challenged by the server in the 401/407 response. If you use PJSIP version 0.7-trunk or PJSIP version 0.7.1 or later, you can put wildcard ("*") as the realm to make PJSIP respond to any realms challenged by the server. If you use older PJSIP, you have to match the realm in the credential with the realm in the challenge. The realm normally would be equal to the domain name, but it doesn't have to. Asterisk, for example, always set the realm to "asterisk".

For [PJSIP_EFAILEDCREDENTIAL](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__CORE__ERRNO.htm#ga935d4205ae50ad6f18a4df98b90d2f6) error:
 - If you encounter this error, most likely it was caused by a wrong credential. Check if the username and password combination is correct.

### How can I attach user specific data to a call?

It depends on what user specific data means.

If user data means an application data, normally a pointer to your application data structure, to be associated with a call, which you want to retrieve later, you can attach this application data with one of these:
 - For outgoing calls, specify the pointer in _user_data_ argument when calling [pjsua_call_make_call()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__CALL.htm#g502b0a6449cc5f67517b72df6a88c727).
 - For incoming calls, call [pjsua_call_set_user_data()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__CALL.htm#g53b9be88398324d940bf484df371d7d2) in `on_incoming_call()` callback to attach your user data.

Once application data is attached to a call, you can retrieve it at any time by calling [pjsua_call_get_user_data()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__CALL.htm#gfd0bf3368f982021cd9b9d3d1735ab6c).

Now for a different view on the question.

If by user data you mean to send custom SIP headers in outgoing SIP messages, you can put the custom headers in the [pjsua_msg_data](http://www.pjsip.org/pjsip/docs/html/structpjsua__msg__data.htm) structure, which you can specify when sending SIP requests (for example, when sending INVITE, IM message, etc.). This will be explained [#custom-header below].

### How can I add a header or any header to outgoing INVITE?

You can put any headers in the [pjsua_msg_data](http://www.pjsip.org/pjsip/docs/html/structpjsua__msg__data.htm) structure, which you can specify when sending SIP requests (for example, when sending INVITE, IM message, etc.). Here is a snippet on how to put a custom SIP header as _pjsua_msg_data_:
```c
    ..
    pjsua_msg_data msg_data;
    pjsip_generic_string_hdr my_hdr;
    pj_str_t hname = pj_str("My-Header");
    pj_str_t hvalue = pj_str("This is the content of My-Header");

    pjsua_msg_data_init(&msg_data);
    pjsip_generic_string_hdr_init2(&my_hdr, &hname, &hvalue);
    pj_list_push_back(&msg_data.hdr_list, &my_hdr);

    // Specify the msg_data in pjsua_im_send(), for example
    pjsua_im_send(.., &msg_data, NULL);
```

The above snippet will add "`My-Header: This is the content of My-Header`" to outgoing IM request. More than one headers can be added to `pjsua_msg_data`, of course.


### With ICE enabled, INVITE packet can exceed MTU/1500 bytes. How can I reduce the message size?

If MTU is an issue, the best solution is to use TCP or TLS transport rather than UDP transport where MTU will not be a problem. The following information is provided as a guideline to reduce message size.

Please see ticket #342 for info. Basically there are few settings to configure to make PJSIP sends smaller packet:
 1. Configure PJSIP to send compact form of SIP headers, as follows. This will reduce SIP message size by approximately 50 bytes.
  ```
   extern pj_bool_t pjsip_use_compact_form;
 
   // enable compact form
   pjsip_use_compact_form = PJ_TRUE;
```
 1. Suppress the inclusion of _Allow_ header in outgoing requests, by setting `PJSIP_INCLUDE_ALLOW_HDR_IN_DLG` macro to 0 in `config_site.h`. This will reduce SIP message size by approximately 86 bytes.
 1. Suppress the inclusion of SDP `rtpmap` attribute for static payload types, by setting `PJMEDIA_ADD_RTPMAP_FOR_STATIC_PT` macro to 0 in `config_site.h`. Note that this setting should not cause bad effects for communication, since SDP `rtpmap` attributes for static payload types are optional. This will reduce SIP message size by approximately 65 bytes.
 1. Disable RTCP (advertisement) in SDP, by setting `PJMEDIA_ADVERTISE_RTCP` macro to 0 in `config_site.h`. When RTCP is disabled, no RTCP packets will be sent or received, and this will cause some RTCP TX statistics (including RTT report) to be unavailable. Other RTCP statistics such as RX statistics, as well as number of TX packets, will still be available since these values are generated locally. Disabling RTCP will reduce SIP message size by approximately 235 bytes for ICE with three candidates.
 1. Disable bandwidth modifier in SDP, by setting `PJMEDIA_ADD_BANDWIDTH_TIAS_IN_SDP` macro to 0 in `config_site.h`. Check the bandwidth modifier setting [docs](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONFIG.htm#gaf9378fa9b1b28c90492dda020bd8e893) for more info. This will reduce SIP message size by approximately 14 bytes.
 1. If DTMF via RFC2833/`telephone-event` is not needed, it can be disabled by setting `PJMEDIA_RTP_PT_TELEPHONE_EVENTS` macro to 0 in `config_site.h`. This will reduce SIP message size by approximately 53 bytes.
 1. Last resort, disable some unused network interfaces in the system to reduce the number of ICE candidates advertised in SDP. On Windows for example, it's quite common to have some Loopback network interface, and disabling it doesn't seem to cause (too much) harm.
 1. In pjsua, you can use `--use-compact-form` option to reduce the message size.

Since PJSIP version 1.4, we have a feature to *automatically switch transport to TCP* when request size is larger than (default) 1300 bytes. See ticket #831 for more info.


### How can I instantiate multiple PJSIP stacks in my application?

You don't need to. This may be necessary with other SIP stacks, but PJSIP inherently supports multiple identities (or accounts) throughout the libraries, so one instance of the stack can be used to perform multiple, separate registration and invite sessions.

### How can I support INFO method or other SIP methods not mentioned in PJSIP?

Creating SIP method in pjsip is very simple:

```c
const pjsip_method info_method = 
{
   PJSIP_OTHER_METHOD,
   { "INFO", 4 }
};
```

Once you have this, you can then create an [independent request](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__ENDPT__STATELESS.htm#g6a5dc2cd5b43a1adf869c9746593f818) or [request within dialog](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__DIALOG.htm#g8e057a2b3b89d071a2027eba4321751f) of this method and send it [statelessly](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__ENDPT__STATELESS.htm#g155a9b9dce2138e91605d6b7561d70a3), [statefully](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__TRANSACT__UTIL.htm#ga4c9a6482b6077351daf2f7974ae7371), or [inside dialog](http://www.pjsip.org/pjsip/docs/html/group__PJSIP__DIALOG.htm#gb2ec46bfa4a8fd5fdf96cda2bb477355). The [Dev Guide PDF](http://www.pjsip.org/docs.htm) will explain this in more detail.

For DTMF INFO, [pjsua](http://www.pjsip.org/pjsua.htm) application supports sending INFO request with _application/dtmf-relay_ payload, please see [pjsua manual](http://www.pjsip.org/pjsua.htm) for details. Also _pjsua_ is able to handle incoming INFO request. Please see the source code of pjsua application for more information.

### What is the difference between proxy and outbound proxy setting?

The `--proxy` option in [pjsua](http://www.pjsip.org/pjsua.htm) application corresponds to `pjsua_acc_config.proxy` setting in PJSUA-LIB. This specifies the route set that is specific for the particular SIP account.

The `--outbound` option corresponds to `pjsua_config.outbound_proxy` setting in PJSUA-LIB. This specifies a global route set that is applicable for the whole endpoint (rather than a particular account), and will be used for all accounts in the application. 

When `--service-route` option (this option corresponds to `pjsua_acc_config.enable_service_route` setting in PJSUA-LIB) is enabled for the account (default is disabled), the `--proxy` settings will be updated with the content of `Service-Route` header in successful REGISTER response. In other words, if `Service-Route` header is not present in 2xx REGISTER response, the `--proxy` settings for the account will be cleared.

Unlike `--proxy` option, the route settings in `--outbound` option are not be affected by `Service-Route` processing.

Both `--proxy` and `--outbound` options can be specified multiple times in _pjsua_ command line to specify more than one servers.

When both settings are present, the initial total route set for a particular account is built by appending the servers in `--proxy` option *to* the servers in `--outbound` option. 

For example:

Account A has the following `--proxy` setting:
```
 --proxy sip:PA1;lr
 --proxy sip:PA2;lr
```

Account B has the following `--proxy` setting:
```
 --proxy sip:PB;lr
```

And the `--outbound` setting is the following:
```
 --outbound sip:PO;lr
```

With the above settings, the initial route set for account A will be computed as:
```
 Route: <sip:PO;lr>, <sip:PA1;lr>, <sip:PA2;lr>
```

While the initial route set for account B will be computed as:
```
 Route: <sip:PO;lr>, <sip:PB;lr>
```

If `--service-route` option is enabled for both accounts, and suppose the 2xx REGISTER responses for both accounts do not have `Service-Route` header, then the route sets for both accounts will be updated to contain only the outbound proxy:
```
 Route: <sip:PO;lr>
```

### How Can I Extract a Particular Header from Incoming Message

The [[SIP_Message_Buffer_Event]] page describes in detail how to extract SIP messaging elements from a `pjsip_event` object. The `pjsip_event` object should have been provided in the callback.

If you have `pjsip_rx_data` object rather than `pjsip_event` object, then extracting the SIP message is easier. You can find the SIP messaging elements (the SIP message and shortcuts to important headers) in `msg_info` field of the `pjsip_rx_data` object.

### I'm having deadlock in my application. What went wrong?

You need to acquire mutexes in uniform order. Please see [Mutex Lock Ordering in PJSUA-LIB](PJSUA_Locks) for more information.

### How can I configure PJSIP for IMS?

To configure PJSIP to register to an IMS/3GPP network, first declare these in your `config_site.h`:

```c
 #define PJSIP_HAS_DIGEST_AKA_AUTH 1
```

Then configure pjsua with something like these:

```
--id sip:alice@open-ims.test
--registrar sip:open-ims.test
--proxy sip:pcscf.open-ims.test:4060;lr
--realm open-ims.test
--username alice@open-ims.test
--password alice
--use-ims
```

### I'm trying to register to a server, but PJSIP treats the 200/OK response as unregistration. Why?

*_Update: this has been fixed by ticket #534. We're keeping this entry for reference only.*_

Since circa version 0.8 and up to version 0.9, the registration client session (pjsip_regc.c) has stricter checks on the Contact header(s) sent by registrar in the 200/OK response to REGISTER request. This is necessary to support multiple registrations (the same AOR is registered more than once in the server by multiple user agents), and this is how it is supposed to be done in the first place according to RFC 3261.

Unfortunately this breaks "compatibility" with some servers, because these servers incorrectly return different Contact header(s) in the response, causing PJSIP to fail to find it's registered Contact header. When this happens, PJSIP will treat the response as unregistration response, regardless whether it's a successful (200 class) response.

The treatment of Contact header(s) in REGISTER response are specified in _Section 10.2.4 Refreshing Bindings_ of RFC 3261:
  _"Each UA is responsible for refreshing the bindings that it has previously established.  A UA SHOULD NOT refresh bindings set up by other UAs."_

  _"The 200 (OK) response from the registrar contains a list of Contact fields enumerating all current bindings.  The UA compares each contact address to see if it created the contact address, using comparison rules in Section 19.1.4.  If so, it updates the expiration time interval according to the expires parameter or, if absent, the Expires field value."_


Some common mistakes by the server:
 1. Server modifies the Contact header when client is behind NAT. For example, client (PJSIP) sends this REGISTER request with private IP address in the Contact:
    ```
     REGISTER sip:pjsip.org SIP/2.0
     Contact: <sip:user@192.168.0.14>
     ..
```
    and server responds with this response which modifies the Contact header with the source (public) address of the request:
    ```
     SIP/2.0 200 OK
     Contact: <sip:user@1.1.1.1:1234>;expires=300
     ..
```
    This for example happens with wrong configuration in (Open)SER, where the configuration script uses '''fix_nated_contact()''' instead of '''fix_nated_register()''' in the registration handler.
 1. Server does not return the *exact* URI in the response, causing URI comparison (to find the registered Contact header in the response) to fail. The URI comparison rules are very strict, and they are described in _Section 19.1.4 URI Comparison_ of RFC 3261. Some of the points in the section:

      ''"An IP address that is the result of a DNS lookup of a host name does not match that host name."''

      ''"A URI omitting any component with a default value will not match a URI explicitly containing that component with its default value."''

 This means these two URI's are *not equivalent* (hostname vs IP address):
 
   `<sip:user@localhost>` <BR>
   `<sip:user@127.0.0.1>`

 And neither are these (port number is not specified, eventhough it's the default):
 
   `<sip:user@192.168.0.1:5060>` <BR>
   `<sip:user@192.168.0.1>`

 Nor these (transport parameter is omitted, eventhough it's the default):
 
   `<sip:user@192.168.0.1;transport=udp>` <BR>
   `<sip:user@192.168.0.1>`

#### Solutions
There are few solutions to handle this situation:
1. If the server is (Open)SER, use *fix_nated_register()* instead of *fix_nated_contact()* in the registration handler.
2. For other servers, fix the server because it violates the standard.
3. And finally as the last resort if you are unable to do the above, you can disable the strict registration Contact header checking in PJSIP. There are couple of new configuration options introduced in PJSIP v0.9 to control this:
    - to disable the strict checks on compile time, declare this in your `config_site.h`:
    
      ```
      #define PJSIP_REGISTER_CLIENT_CHECK_CONTACT 0
      ```
      
    - to disable the check on run-time, add this statement anywhere before sending the REGISTER request (you may do this even before initializing PJSIP) to change the process wide setting:
    
      ```
      #include <pjsip/sip_config.h>
     
      pjsip_cfg()->regc.check_contact = PJ_FALSE;
      ```
      
 When the strict check is disabled, the client registration session will calculate the expiration time (which determines whether it should treat the response as successful registration or unregistration) with the following rule instead:
 
- it will skip the Contact headers and get the expiration time from the ''Expires'' header instead.
- when ''Expires'' header is not present, it will get the value from the expires parameter of the Contact header, regardless of the URI specified in the Contact header


### PJSIP prints "IP address change detected" then immediately sends unregistration. Why?

This feature is part of NAT traversal feature of PJSUA-LIB. It works by comparing the Contact URI that we use in the REGISTER request against the address and port that the server returns to us in the 200/OK response of REGISTER request. If the addresses are different, PJSUA-LIB would reconstruct a new Contact URI based on this address info, unregister the existing Contact, and simultaneously send a new registration with the new Contact URI.

This feature is required when we're working with a RFC 3261 compliant servers, which would blindly (and correctly) send inbound requests to client's Contact URI.

This feature can be disabled by setting [pjsua_acc_config.allow_contact_rewrite](http://www.pjsip.org/pjsip/docs/html/structpjsua__acc__config.htm#22961bb72ea75f7ca7008464f081ca06) to zero. The default is to enable this for all transports, including UDP, TCP, and TLS.

### I saw PJSIP sends multiple REGISTER requests, one unregistration and one registration. Why?

This is the same issue as "IP address change detected" [#regipchange above].

### My machine has multiple NICs (multihomed) and PJSIP chooses the wrong IP interface

If the machine is multihomed (such as when VPN is used), PJSIP will use the following logic to determine which *initial* IP address is used for the Contact and Via header. This was implemented in ticket #1412 for version 2.1.

The initial value will take into account whether STUN is enabled or disabled in the account. If it is enabled, the STUN address will  be used. If it is disabled, local IP will be used. For UDP transport, if STUN is not used or disabled for the account, an attempt will be made to use the correct IP interface to be placed in the Contact URI, by querying the OS about the interface to send to the destination. This would work well for LAN destinations; if the destination is across the Internet, then whatever interface that is used to connect to it will be used by PJSIP. Thus the selected address would depend on the OS routing. Note that this is OS behavior and not PJSIP.

No change for TCP; the correct IP has already been selected in the Contact URI.

If registration is enabled, the correct address of Contact and Via header are by default recalculated again by looking at the REGISTER response. Please see the documentation of `allow_contact_rewrite` and `allow_via_rewrite` in the `pjsua_acc_config`.


### The pj_gethostip() algorithm
This is only for reference.

An IP address will be choosen by using [pj_gethostip()](http://www.pjsip.org/pjlib/docs/html/group__pj__addr__resolve.htm#g410b1bd02dcabf108b129e95368beef4) function. Since version 1.2 this function selects which IP interface to use based on a scoring algorithm as follows:
  - add 1 to the score of the IP that is resolved from gethostbyname(gethostname())
  - add 2 to the score of the IP that is used as the default interface
  - add 1 to the score of all interfaces from the interface enumeration. 
  - add the end of the algorithm, choose interface with the highest score

(Note: please see ticket #800 for the algorithm used on PJSIP version older than 1.2)

This IP address then will be used in the Contact and Via header of the outgoing request

If REGISTER is used, then this is becoming less of an issue. PJSUA-LIB will inspect the 200/OK response, check if the IP/port number seen by the server match the IP/port that we use in Contact, and if they're not the same, PJSUA-LIB will update the registration by sending un-REGISTER and new REGISTER with a new Contact. This new Contact then will be used for subsequent requests generated on behalf of the account.


### How to implement failover with PJSIP?

Our DNS SRV failover support is only limited to TCP (or TLS) connect() failure, which in this case pjsip will automatically retries the next server. But even then, there is no mechanism to flag that a server has been failing, which means that the next request may try the same server again and triggering the failover again. 

What we've been suggesting is to implement the failover mechanism in the application layer. In this case, the application queries the list of available servers either with gethostbyname(), DNS SRV, or by other means. It then specifies which server to use by putting the IP address as proxy parameter (i.e. Route header) in the account config. The mechanism to test the wellness of a server and when to initiate the failover is totally controlled by the application. The application can change which server to use by changing the account proxy setting with pjsua_acc_modify().

----

## NAT Questions

### What NAT features does PJSIP support?

Quite a few:
 - On the SIP side, PJSIP supports Symmetric Response Routing (`rport`) and STUN.
 - On the media side, application can choose the normal UDP media transport (with STUN support) or the ICE media transport.
 - The UDP media transport uses symmetric socket, and by default it will switch transmission to the source address of the RTP/RTCP packet if these addresses are different than the destination address. Application may disable this feature if it doesn't want it.
 - For the media, the [media stream](http://www.pjsip.org/pjmedia/docs/html/group__PJMED__STRM.htm) will periodically transmit RTP packets during silence period, to keep NAT binding open. Also it will disable VAD for the first few hundred milliseconds after it is started, to _hole-punch_ any NATs in between the endpoints. Please see [PJMEDIA_CODEC_MAX_SILENCE_PERIOD](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONFIG.htm#g691ce80f0b4f2844cb9270af4665cdc8) and [PJMEDIA_STREAM_VAD_SUSPEND_MSEC](http://www.pjsip.org/pjmedia/docs/html/group__PJMEDIA__CONFIG.htm#gced8a0865fc8087f217067202b575f7f) settings on how to fine tune this behavior.
 - With ICE media transport, the transport periodically sends STUN keep-alive requests to keep NAT binding open, throughout the life of the application. The transport will also update its mapped address should the binding has changed. Note that this feature is not available for UDP media transport.


### Which STUN-bis draft does PJNATH support?

We support [draft-ietf-behave-rfc3489bis-15](http://tools.ietf.org/html/draft-ietf-behave-rfc3489bis-15). But since STUN-bis (rfc3489bis) is updated often, please look at [PJNATH documentation](http://www.pjsip.org/pjnath/docs/html/index.htm) for the most up to date information.

### Which ICE draft does PJNATH support?

We support [draft-ietf-mmusic-ice-19](http://tools.ietf.org/html/draft-ietf-mmusic-ice-19). But since ICE is updated often, please look at [PJNATH documentation](http://www.pjsip.org/pjnath/docs/html/index.htm) for the most up to date information.

### Which TURN draft does PJNATH support?

At the time of this writing, http://tools.ietf.org/html/draft-ietf-behave-turn-07 draft-ietf-behave-turn-07]. But since TURN is updated often, please look at [PJNATH documentation](http://www.pjsip.org/pjnath/docs/html/index.htm) for the most up to date information.

### What STUN-bis features does PJNATH support?

Currently everything in RFC3489bis, including `MESSAGE-INTEGRITY` and `FINGERPRINT`. STUN over TCP is also supported, and it is used by the TURN client.

### Is there any simple TURN client which I can use to test my TURN implementation?

Yes. There is a simple TURN client implementation in `pjnath/src/pjturn-client` directory, which will be built by default by the `make` command. If you use Visual Studio, you can build this application from within `pjnath/build/pjnath.dsw` workspace.

This is a simple command line program to perform as STUN or TURN client. It supports STUN, TURN, short-term or long term credential, as well as FINGERPRINT mechanism.

### Is there any simple TURN server in the samples?

Yes. There is a simple TURN *server* implementation in `pjnath/src/pjturn-srv` directory, which will be built by default by the `make` command. If you use Visual Studio, you can build this application from within `pjnath/build/pjnath.dsw` workspace.

This is a simple command line program to perform as STUN or TURN server. It supports STUN, TURN, and long term credential, as well as FINGERPRINT mechanism.

_Update:_
 As of version 1.4-ish, the TURN server sample is not well maintained anymore. This sample application was developed when there was no open source TURN server available, and now that there is one available, use that instead. The TURN *client* part of PJNATH is kept up to date though.


----

## Performance

There are few configuration settings to tweak to reduce the CPU usage of the application or to produce the best performance out of pjsip:
 1. *Echo canceller*. The software AEC probably is the most CPU intensive module in PJSIP. To reduce the CPU usage, shorten the EC tail length to lower value (the `pjsua_media_config.ec_tail_len` setting), or even disable it altogether by setting `pjsua_media_config.ec_tail_len` to zero.
 1. *Float vs fixed point*. If your platform does not support floating point, disable floating point in PJSIP build, by declaring `PJ_HAS_FLOATING_POINT` to zero in your `config_site.h`.
 1. *Codec*. Use low complexity codec such as _pcmu_ or _pcma_. When using _pcmu_ or _pcma_, make sure pjmedia chooses the table based implementation, by setting `PJMEDIA_HAS_ALAW_ULAW_TABLE` macro to 1 (the default is normally enabled, but it may worth double-checking).
 1. *Avoid resampling*. Resampling is a CPU intensive process, thus it should be avoided if you can, by choosing uniform clock rate for all media components (sound device, conference bridge, codecs, WAV files, etc.).
 1. *Choose effective sampling rate*. Make sure that PJSUA-LIB selects the most effective sampling rate/clock rate for your application. For example, if the application only supports narrowband codecs (G.711, GSM, iLBC, G.723, or G.729), then the best sampling rate to choose would be 8KHz. Choosing higher sampling rate will only just waste CPU power since with higher sampling rate, the more processing is needed. With _pjsua_, sampling rate can be forced with `--clock-rate` option. In the application, this can be achieved by setting `pjsua_media_config.clock_rate` field.
 1. *Conference bridge vs audio switchboard*. If you don't need conferencing, you may want to consider replacing the conference bridge with the [audio switchboard](switchboard) which is lighter. You will loose conferencing feature, but as a bonus the audio latency will improve. To use the audio switchboard, declare `PJMEDIA_CONF_USE_SWITCH_BOARD` to non-zero in your `config_site.h`
 1. *Logging*. The default logging level is 5, which provides verbose information just in case some debugging is needed. When absolute performance is needed, you can decrease the logging verbosity level to 3 so that only vital information is displayed. This can be done by, either at compile time by setting `PJ_LOG_MAX_LEVEL` macro (in `config_site.h` as usual), or at run-time by calling `pj_log_set_level()`.
 1. *Threads*. Use the optimum number of SIP worker threads in the application. The optimum number would be equal to the number of processors (or processor cores) in the system.
 1. *Run-time checks*. All the libraries are equipped with run-time checks to prevent bad parameters from crashing the software. This feature can be disabled by setting `PJ_ENABLE_EXTRA_CHECK` to zero.
 1. *Stack checks*. PJLIB is equipped with stack overflow detection. This feature can be disabled by setting `PJ_OS_HAS_CHECK_STACK` to zero.
 1. *Safe module*. PJSIP is equipped with mutex protection to protect PJSIP modules from being unregistered while they are still being accessed by PJSIP. If the application doesn't add/remove modules dynamically during run-time, you can disable this protection by setting `PJSIP_SAFE_MODULE` to zero.
 1. *Unescape in place*. By default, PJSIP will make a copy of escaped message sequence before unescaping it. You can configure PJSIP to unescape in place by setting `PJSIP_UNESCAPE_IN_PLACE` to one. Note that unescaping in place will modify the original message, so don't do this if the application needs to access the original message after it has been parsed (pjsip does not need this access).
 1. *Hash tolower optimization*. By setting `PJ_HASH_USE_OWN_TOLOWER` to one, the hash function will convert the key to lower case and calculate the hash value in one loop.
 1. *Release mode*. Don't forget to set the appropriate compiler optimization flag, and disable assertion with *-DNDEBUG*.

### How can I configure pjsip to serve thousands of calls?

There are few settings to tweak:
 1. First apply the CPU reduction techniques above to maximize the performance.
 1. Do not use PJSUA-LIB, for now. Please see the issues with using PJSUA-LIB to serve large number of calls [#pjsua-lib-perf below].
 1. By default, PJSIP is configured to handle only 16384 simultaneous SIP transactions and dialogs. This should be enlargeed according to the requirement, by setting both `PJSIP_MAX_TSX_COUNT` and `PJSIP_MAX_DIALOG_COUNT` to the appropriate values (for example, 640*1024-1).
 1. If large number of TCP/TLS connections are needed, increase `PJ_IOQUEUE_MAX_HANDLES` to some large number (the default is only 64).
 1. We've found that the simple GUID generator (used by GNU build system for *nix and MacOS X) will produce duplicate Id after approximately 2^14^ generations. This would cause things like transactions to have duplicated branch as previous transactions! On Linux, the `./configure` script will detect the presence of `libuuid` (part of [e2fsprogs](http://e2fsprogs.sourceforge.net/)) and use it if available, to avoid this problem. If you encounter this problem, please check if `libuuid` is available for `./configure` on your system.

If you are using PJUS-LIB, then the maximum number of calls supported is configurable from `pjsua_config.max_calls` (default is 4). When increasing the limit, compile time options `PJSUA_MAX_CALLS` and `PJ_IOQUEUE_MAX_HANDLES` also needs to be changed accordingly (set the later to approximately 3 times `PJSUA_MAX_CALLS`).

### I try to use PJSUA-LIB to develop a server like application, but performance is poor

That is quite expected, unfortunately. PJSUA-LIB was initially aimed to build user agent client applications, so we didn't design it to handle large number of calls.

The main reason why scalability is bad with PJSUA-LIB is because it uses single conference bridge to terminate all media (calls, WAV files, tone generators, etc.). A conference bridge runs strictly on one thread, which can be the sound device thread (the so called sound device _clock_) or just a thread if no sound device is initialized. Because of this single thread restriction, it's quite easy to understand why PJSUA-LIB does not scale very well.

We are currently looking for other design possibilities to make PJSUA-LIB scale better (suggestions are welcome!). In the meantime, perhaps you can use this approach to make the application scale better.

Basically the idea is to manage the media in the application, rather than in PJSUA-LIB. Since we manage the media ourselves, we can design the media interconnection to whatever suit the requirements. One possible design is to create one conference bridge for each call, so that each call's media (including anything related to the call, such as WAV files, tone generators, outgoing call leg, etc.) runs on its own thread.

Some steps to accomplish this are as follow:
 1. First thing we should do is to stop the PJSUA-LIB's conference bridge from running. This can be accomplished by calling [pjsua_set_no_snd_dev()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#g4b6ffc203b8799f08f072d0921777161). With this call, PJSUA-LIB would not connect the conference bridge to any sound devices (including NULL sound device), so basically it would not run.
 1. Because the main conference bridge is no longer running/working, we cannot use the usual PJSUA-LIB's API to add media ports (functions such as [pjsua_player_create()](http://www.pjsip.org/pjsip/docs/html/group__PJSUA__LIB__MEDIA.htm#g90a2ec9c8516b5ad13b061a46ae1d07a)), since these API adds the media ports to the main bridge, which no longer works of course.
 1. When a call's media is established (like when the call is CONFIRMED), PJSUA-LIB will still register the call's stream to the main bridge, but we can just ignore this. The main bridge has been stopped, so although the stream is _registered_ to it, it won't try to retrieve or send any audio frames from/to the stream.
 1. Since we're not using the main bridge anymore, the call's slot number in `pjsua_call_info.conf_slot` should not be used anymore.
 1. Now that the main bridge has been stopped, we can manage the media ourselves. We can create one conference bridge for each call, and attach it to a master port to make it _run_:
```c
struct call_data
{
  pj_pool_t           *pool;
  pjmedia_conf        *conf;
  pjmedia_port        *cport;
  pjmedia_port        *null;
  pjmedia_master_port *m;
  int                  call_slot;
};

static void call_media_init(pjsua_call_id call_id)
{
   pj_pool_t *pool;
   struct call_data *cd;
   pj_status_t status;

   pool = pjsua_pool_create("mycall", 1000, 1000);
   cd = PJ_POOL_ZALLOC_T(pool, struct call_data);
   cd->pool = pool;

   pjsua_call_set_user_data(call_id, (void*)cd);

   status = pjmedia_conf_create(pool, ..., PJMEDIA_CONF_NO_DEVICE, &cd->conf);
   cd->cport = pjmedia_conf_get_master_port(cd->conf);
   status = pjmedia_null_port_create(pool, ..., &cd->null);
   status = pjmedia_master_port_create(pool, cd->null, cd->cport, 0, &cd->m);
   status = pjmedia_master_port_start(cd->m);
}
```
 1. Implement `on_stream_created()` callback of `pjsua_callback`. This callback notifies application when a stream has been created and about to be registered to the bridge. We'll use this callback to add the stream's media port to our own conference bridge:
```c
static void on_stream_created(pjsua_call_id call_id, 
			      pjmedia_session *sess,
                              unsigned stream_idx, 
			      pjmedia_port **p_port)
{
  pjmedia_conf_add_port(cd->conf, cd->pool, *p_port, NULL, &cd->call_slot);
}
```
 1. Add other media ports to the conference bridge as necessary.
 1. Since stream may be destroyed during a call (for example, when call is put on hold), we need to remove the stream from our conference bridge when the stream is destroyed, otherwise application will crash because the conference bridge tries to retrieve/put audio frames from/to a non-existant stream. This can be done by implementing `on_stream_destroyed()` callback:
```c
static void on_stream_destroyed(pjsua_call_id call_id,
                                pjmedia_session *sess, 
				unsigned stream_idx)
{
  pjmedia_conf_remove_port(cd->conf, &cd->call_slot);
}
```
 1. Finally, don't forget to release the resources when the call is disconnected. 
```c
static void call_media_deinit(pjsua_call_id call_id)
{
  struct call_data *cd;

  cd = (struct call_data*) pjsua_call_get_user_data(call_id);
  if (!cd)
     return;

  pjmedia_master_port_stop(cd->m);
  pjmedia_master_port_destroy(cd->m, PJ_FALSE);

  pjmedia_conf_destroy(cd->conf);
  pjmedia_port_destroy(cd->null);

  ...

  pjsua_call_set_user_data(call_id, NULL);
}

static void on_call_state(pjsua_call_id call_id, pjsip_event *e)
{
   pjsua_call_info call_info;

   pjsua_call_get_info(call_id, &call_info);

   if (call_info.state == PJSIP_INV_STATE_DISCONNECTED) {
      call_media_deinit(call_id);
   }
}
```

As mentioned earlier, we are currently looking for alternative design to arrange the media for better scalability, so if you have more ideas, they're most welcome!

----

## Footprint

With the default settings, PJSIP is not really optimized for size (nor speed), since the main objective is to have sufficient information for troubleshooting. Taking Windows as reference platform, the executable size of Release build with Visual C++ 6 is as follows:

```
  pjsua_vc6.exe: file size=749,672 bytes

      241664 .data
      102400 .rdata
       24576 .reloc
      536576 .text

  (all numbers in decimal, bytes)
```

*Note:* with default settings, pjsua will include PJNATH/ICE implementation as well as many media goodies (e.g. all codecs), statically linked with the application, which you may not need in your embedded application. Hence the executable size is a bit large for _pjsua_.

The heap usage with 2 connected calls using Speex wideband codec and AEC enabled (press *dd* in pjsua menu, and scroll up to the portion where it dumps the memory pool statistic):

```
>>> dd
..
  Total    908508 of   1046304 (86 %) used!
..
```

To reduce the executable size, you can apply the following settings:
 1. *Reduce logging verbosity*. The default logging level is 5, which provides verbose information just in case some debugging is needed. You can decrease the logging verbosity level to 3 so that only vital information is displayed, by setting `PJ_LOG_MAX_LEVEL` macro (in `config_site.h` as usual). This will reduce executable size by approximately *28 KB*.
 1. *Turn off logging*. Alternatively you can disable logging altogether, by setting `PJ_LOG_MAX_LEVEL` to 0. This will reduce executable size by another *28 KB*.
 1. *Disable Speex AEC*, by setting `PJMEDIA_HAS_SPEEX_AEC=0`, to reduce executable size by *32 KB*.
 1. *Disable resampling*, by setting `PJMEDIA_HAS_LIBRESAMPLE=0`, to reduce executable size by *45 KB*.
 1. *Disable unused codecs*. To leave with only G.711 codecs (_pcma_ and _pcmu_), disable speex with `PJMEDIA_HAS_SPEEX_CODEC=0`, disable iLBC with `PJMEDIA_HAS_ILBC_CODEC=0`, disable GSM codec with `PJMEDIA_HAS_GSM_CODEC=0`, and disable L16 codecs with `PJMEDIA_HAS_L16_CODEC=0`. This will reduce executable size by approximately *114 KB*.
 1. *Disable alaw/ulaw table*. By default, a table based alaw/ulaw implementation is used. You can disable this by setting `PJMEDIA_HAS_ALAW_ULAW_TABLE=0`, which makes PJMEDIA to calculate the alaw/ulaw value rather than using the table. This will reduce executable size by approximately *28 KB*.
 1. *Disable error string*. All libraries keep the description of the error codes in some static variables. You can omit this error description by setting `PJ_HAS_ERROR_STRING=0`. When the error description is omitted, `pj_strerror()` will just print the error code rather than the error description. You can then look for the error description in libraries source codes, or by searching on PJSIP website. Omitting the error description will reduce executable size by approximately *20 KB*.
 1. *Disable run-time checks*. All the libraries are equipped with run-time checks to prevent bad parameters from crashing the software. You can disable this feature by setting `PJ_ENABLE_EXTRA_CHECK` to zero. This will reduce executable size by approximately *20 KB*.
 1. *Disable stack checks*. PJLIB is equipped with stack overflow detection. You can disable this feature by setting `PJ_OS_HAS_CHECK_STACK` to zero, to reduce executable size by approximately *4 KB*.
 1. *Disable CRC32 table*, by setting `PJ_CRC32_HAS_TABLES=0`, to reduce executable size by about *1 KB*, only if you use ICE.
 1. *Use your own sound device abstraction*, rather than PortAudio. If you are porting PJSIP to an embedded platform, you will need to create your own sound device abstraction. So supposing we don't use PortAudio and use the NULL sound device implementation (`PJMEDIA_SOUND_IMPLEMENTATION=PJMEDIA_SOUND_NULL_SOUND`), we will reduce executable size by approximately *49 KB*.

With all above optimizations set, we now have pjsua size (still with ICE/PJNATH and many media goodies like conference, WAV, etc. *statically linked* in the executable):

```
  pjsua_vc6.exe: file size= 381,032 bytes

   184320 .data
     8192 .rdata
    16384 .reloc
   319488 .text
```

Using the same settings, if we take the executable size of *simpleua.exe* (this is a sample program to do simple call with audio, without conference bridge nor ICE/STUN):

```
  simpleua.exe: file size= 155,648 bytes

    28672 .data
     4096 .rdata
   139264 .text
```

At this point, the heap memory usage of pjsua with 2 calls has been reduced by about 100 KB:

```
>>> dd
..
 Total    793624 of    909024 (87 %) used!
..
```

We still want more heap usage reductions, of course!

Now, assuming that the product will only need to support, say, 8 calls, we can apply these settings to *reduce heap memory usage*:
 1. *Transaction/dialog/call count*. Set the maximum number of concurrent transactions/dialogs/calls with
```c
#   define PJSIP_MAX_TSX_COUNT 		31
#   define PJSIP_MAX_DIALOG_COUNT 	31
#   define PJSUA_MAX_CALLS		31
```
 1. *Optimize pool sizes*. These settings not only will reduce heap memory usage, but will also prevent the libraries from allocating too many large memory blocks. With the default settings, most memory pools are configured to allocate memory in 4KB blocks, and some system like Symbian will have difficulties in providing these blocks to PJSIP. Use the following setting to reduce the memory block size used by memory pools, at the expense of more calls to system's memory allocators (`new` or `malloc`) to allocate memory:
```c
#   define PJSIP_POOL_LEN_ENDPT		1000
#   define PJSIP_POOL_INC_ENDPT		1000
#   define PJSIP_POOL_RDATA_LEN		2000
#   define PJSIP_POOL_RDATA_INC		2000
#   define PJSIP_POOL_LEN_TDATA		2000
#   define PJSIP_POOL_INC_TDATA		512
#   define PJSIP_POOL_LEN_UA		2000
#   define PJSIP_POOL_INC_UA		1000
#   define PJSIP_POOL_TSX_LAYER_LEN	256
#   define PJSIP_POOL_TSX_LAYER_INC	256
#   define PJSIP_POOL_TSX_LEN		512
#   define PJSIP_POOL_TSX_INC		128
#   define PJMEDIA_SESSION_SIZE		1000
#   define PJMEDIA_SESSION_INC		1000
```

With these settings applied, heap memory usage will be reduced very significantly. Looking at heap memory usage of pjsua with two G.711 calls:

```
pjsua_vc6 --clock-rate 8000 --ec-tail 0 --max-calls 2 --no-tcp

>>> dd
..
  Total    120532 of    150344 (80 %) used!
..
```

So only about 150 KB for two calls, I think that should be affordable.


### How can I reduce the heap usage of ICE?

See [PJNATH Heap/RAM Usage Analysis and Optimization](PJNATH_Memory_Usage).


----

## Windows Specific Questions

For this, you will need to have ActiveX wrapper for PJSIP. Unfortunately, at this point we don't provide ActiveX projects for PJSIP, but you can use one from this project:

 - [Sipek Phone project](http://sipekphone2.googlepages.com/), created by Sasa Coh, is a project to build a SIP softphone using .NET, and it has an PJSIP ActiveX wrapper as part of the project.

A wrapper is also offered by RobertT: [pjsip4net](https://github.com/siniypin/pjsip4net/)

### Compile problem with iphlpapi.h

Q: I'm continuing to build under 
, I download the directxSDK and puts its lib and include dir into the pjsip project But I having a strange error during the build, the Microsoft compiler is complaing about que Microsoft code). Let me show the code and the error:

 ```
Code:
ULONG
WINAPI
GetIpStatisticsEx(
    OUT PMIB_IPSTATS Statistics,
    IN ULONG Family
    );

Error:
1>e:\arquivos de programas\microsoft sdks\windows\v6.1\include\iphlpapi.h(390) : 
error C2146: syntax error : missing ')' before identifier 'Statistics'
```

A: Quoting Alan J. Bond's [post on PJSIP mailing list](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-July/003667.html):

 Please check the version of Windows SDK you are using.  Here are the details I previously posted about this problem:

 Windows SDK for Windows 2008 (6001.18000.367) has a typo in iphlpapi.h. The PJSIP project will not build with this SDK version unless iphlpapi.h is corrected.  Nor will anything else using iphlpapi.h with _WIN32_WINNT defined as 0x4000 (for NT4 backward compatibility, not commonly used these days).  It will throw up at this point in iphlpapi.h

 ```
#if (NTDDI_VERSION >= NTDDI_XP)
ULONG
WINAPI
GetIpStatisticsEx(
    OUT PMIB_IPSTATS Statistics,
    IN ULONG Family
    );
```
 ... complaining that PMIB_IPSTATS is undefined.  This is because it erroneously enters this #if block because NTDDI_XP (which should be NTDDI_WINXP) is undefined.  The NTDDI_xxx symbols are all defined in sdkddkver.h

 Please note that this is specific to this particular SDK version.  Just find the above in iphlpapi.h and change NTDDI_XP to NTDDI_WINXP.



----

## MSys/MinGW Specific Questions

If you have error similar to:

```
In file included from ../include/pj/types.h:33,
                 from ../include/pj/ioqueue.h:33,
                 from ..
../include/pj/config.h:1072:4: error: #error "PJ_HAS_HIGH_RES_TIMER is not defined!"
../include/pj/config.h:1088:4: error: #error "PJ_EMULATE_RW_MUTEX should be defined in compat/os_xx.h"
../include/pj/config.h:1092:4: error: #error "PJ_THREAD_SET_STACK_SIZE should be defined in compat/os_xx.h"
../include/pj/config.h:1092:4: error: #error "PJ_THREAD_ALLOCATE_STACK should be defined in compat/os_xx.h"
..
```

and typically followed by tens of subsequent errors, this is caused by the `configure` script's inability to update the macros in `pj/compat/os_auto.h.in`, causing all of them to be undefined, and this is caused by *newline a.k.a CR/LF problem* of your PJSIP distribution, i.e. files in your PJSIP distribution uses CR/LF as newline.

This isssue was fixed in version 1.8 where critical files that are manipulated by the configure script are forced to have LF newline.

### How can I enable SIP TLS Transport on MinGW?

There may be other ways to enable SIP TLS support in MinGW, but I found that these steps are probably the easiest:
 1. Download [OpenSSL Win32 Installer](http://www.slproweb.com/products/Win32OpenSSL.html). Mine is version 0.9.8d.
 1. Install to `C:\OpenSSL` (you may install to other directory, but this tutorial will refer to `C:\OpenSSL`)
 1. Make copy or soft link to the OpenSSL MinGW libraries since *`aconfigure`* script expects to find `libssl.a` and `libcrypto.a`. With MinGW Bash shell:
    ```
      $ cd /c/OpenSSL/lib/MinGW
      $ ln -s libeay32.a libcrypto.a
      $ ln -s ssleay32.a libssl.a
    ```
 1. Run *`aconfigure`* script with specifying OpenSSL include and lib paths:
    ```
      $ cd /your/pjsip/directory
      $ ./aconfigure CFLAGS='-I/c/OpenSSL/include -O2' LDFLAGS='-L/c/OpenSSL/lib/MinGW'
    ```
 1. In the `aconfigure` output you may see some warnings about `openssl/ssl.h`, but I think that can be safely ignored as long as it concludes that OpenSSL installation is available. You should probably see something like these:
    ```
      ...
      checking for OpenSSL installations..
      checking openssl/ssl.h usability... yes
      checking openssl/ssl.h presence... no
      aconfigure: WARNING: openssl/ssl.h: accepted by the compiler, rejected by the preprocessor!
      aconfigure: WARNING: openssl/ssl.h: proceeding with the compiler's result
      checking for openssl/ssl.h... yes
      checking for SSL_library_init in -lssl... yes
      checking for ERR_load_BIO_strings in -lcrypto... yes
      OpenSSL library found, SSL support enabled
     ..
    ```
 1. Enable TLS transport in your *`pjlib/include/pj/config_site.h`*:
    ```
      #define PJSIP_HAS_TLS_TRANSPORT   1
    ```
 1. Now we can build the project:
    ```
     $ make dep
     $ make
    ```
   

----

## Windows Mobile Specific Questions

Have a look at this [Getting Started | Windows Mobile](Getting-Started/Windows-Mobile) page.

### I've got link error when building pjsua_wince
This may happen with PJSIP version older than 0.9. Quoting [this mailing list post](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-January/001509.html):

 1. Open <dir>\pjsip-apps\build\wince-evc4\wince_demos.vcw from Visual C++ (VS 2005)
 1. Make a config_site.h
 1. Change vsnprintf to vsprintf in <dir>\third_party\portaudio\src\common\pa_debugprint.c
 1. Change target platform and SDK to one you want (e.g. Windows Mobile 5.0 PC emulator and Windows Mobile 5.0 SDK) and then compile

Thanks Vishesh Sharma for the tips.

### pjsua_wince doesn't seem to recognize project dependencies
The problem may be similar to [this thread in PJSIP list](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-January/001541.html):

 _"The pjsua_wince workspace doesn't seem to recognize project dependencies. The libraries doesn't seem to be built when I build pjsua_wince, and I got tons of unresolved symbols during linking"_'

If you follow the thread, in the end the reported just reinstalled the whole VS2005 and WM SDK, and things work as expected.

### I keep getting PJ_ERESOLVE error on Windows Mobile

From our experiments, this is caused by one of these:
 - When the networking is down, pjlib will return PJ_ERESOLVE error when trying to query the IP address of local hostname.
 - Bug in PJSIP, which caused PJ_ERESOLVE error even when the destination address is an IP address. This is supposed to be fixed in ticket #458.

For more info on how to setup networking on Windows Mobile emulator, please see [Lakmal Molligoda post on PJSIP mailing list](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-February/001558.html). The solution in that post has been verified in [another discussion here](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-May/002892.html).

### SIP request doesn't seem to reach the destination, and SIP transaction will time out

An example of this problem can be found on [this post on PJSIP mailing list](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-February/001564.html). From the post, it is reported that Internet Explorer (on the Emulator) is able to connect to network using a proxy, and from the log, PJSIP are sending SIP REGISTER requests to server, but this request cannot reach the server (nor the messages appear in Wireshark capture on local network) and the registration finally times out.

This problem is caused by lack of network connectivity, just like [#wm-resolve PJ_ERESOLVE error on Windows Mobile] above. PJSIP (and SIP programs in general) does not work with HTTP proxy, so even if networking seems to be working with Internet Explorer with proxy configured, SIP messages won't be able to reach the destination unless networking is properly configured. Please see [#wm-resolve PJ_ERESOLVE error on Windows Mobile] topic above on how to configure networking on Windows Mobile/PocketPC emulator.

### Bad audio quality on Windows Mobile

[Tzury Bar Yochay posted this](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-January/001534.html) on PJSIP mailing list:

 _"Within a layout of Asterisk as server, a soft-phone on a desktop workstation (SJPhone), and pjsua_wince on WM5 device I am experiencing the following symptom: Voice spoken at the desktop end is heard well in the mobile device, but not the vice versa. e.g., words spoken on the mobile device yields a metallic effect in the PC Speaker."_

The solution is to increase the sound buffer count to accommodate audio frame burstiness on Windows mobile, by declaring this on your `config_site.h`:

```
  #!c
  #define PJMEDIA_SOUND_BUFFER_COUNT  16
```

Increasing sound buffer count will increase audio latency, so please do some experiments to get the lowest value to get the best latency without breaking the audio quality.


----


## Linux/uC-Linux Specific Questions

Have a look at this [Getting Started | GNU](Getting-Started/Autoconf) page.

----

## MacOS X Specific Questions

Have a look at this [Getting Started | GNU](Getting-Started/Autoconf) page.

### How can I build universal binary for MacOS X?

Universal binary means one binary that will work for both Intel and PPC version of OSX. Ruud Klaver reported that the following configure command will build universal binary:
 ```
CFLAGS="-arch ppc -arch i386" \
LDFLAGS="-arch ppc -arch i386" \
./configure
```
Notes:
 - Specify additional option "`-isysroot /Developer/SDKs/MacOSX10.4u.sdk`" in above `CFLAGS` when building from PPC, please also make sure that the SDK is installed.
 - Do not do '`make dep`' as it won't work for multiple -archs targets.
 - Apply patch r2975 when working with the new [Audio Device API](Audio_Dev_API), the patch will be included in 1.5 onward.

### Are there any ready to use softphone or open source SIP client for MacOS X?

Have a look at [Mac Communicator](http://www.remwave.com/Communicator/index.html) from [Remwave](http://www.remwave.com).

----

## Symbian Specific Questions

### What Symbian Platforms and Development Tools are Supported by PJSIP?
As the supported platforms are constantly updated, please see [PJSIP for Symbian](http://www.pjsip.org/sip_symbian.htm) page for the details.

### How can I build PJSIP for Symbian?

We have provided a thorough instructions at the [PJSIP for Symbian](http://www.pjsip.org/sip_symbian.htm) page, please check it out. In parallel, there is an even more thorough instructions on [using PJSIP with Carbide C++ on S60 3rd Edition platform](DevelopingSymbianAppWithCarbide) which should cover everything including on-device debugging.

### Missing Separator Error

One user [reported this compile error](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-February/001608.html), something like:

 ''"\Symbian\9.1\S60_3rd_MR\EPOC32\BUILD\project\pjproject\build.symbian\PJLIB\GCCE\PJLIB.GCCE *** missing separator.
 Stop."''

This problem may be similar to [this problem](http://discussion.forum.nokia.com/forum/archive/index.php/t-74288.html) reported on Nokia Forum. See if adding ARM toolchain to the PATH (`C:\Program Files\CSL Arm Toolchain\bin`) solves it.

If not, please check that you have the correct Perl version for the SDK. Try reinstalling everything (Perl, ARM toolchain, and SDK) and see if it helps.

*Update:*
 Samer Faour reported [a working fix for this problem](http://lists.pjsip.org/pipermail/pjsip_lists.pjsip.org/2008-May/002830.html) in PJSIP list. Please follow his instructions in the link for a possible fix.

### Fail to Install TRK Application on the Phone

 _I followed the Symbian tutorial and got this error when installing TRK application on my N70 phone:_

   _"The application installer in the phone does not support the file format of the application that was tried to be installed."_

The Nokia N70 phone is a S60 2nd Edition device thus it will not work with the tutorial since the tutorial uses S60 3rd Edition. If you wish to work on S60 2nd Edition device, you will need to download the appropriate SDK first. But please note that we have not tested PJSIP with S60 2nd Edition, so few things may not work. For example, you may not get full duplex audio, and also some instructions on the tutorial may not apply anymore. Your mileage may vary.

### How to play audio to the earpiece rather than to the loudspeaker?

With *Multimedia Streaming* API that we use as the implementation of sound device on Symbian, audio will be played to the loudspeaker by default, and this API does not provide the capability to switch the audio to earpiece (or in Nokia term, private audio device). So the short answer to the question is, no, we can't.

But there could be some workarounds:
 - if you plug-in headset or accessory device to your phone, the audio will be routed to the headset automatically.
 - some say that if you reduce the audio level played to the speaker, the phone will automatically switch the audio routing to earpiece. I haven't verified this myself though.

Alternatively you can use the *Audio Proxy Server (APS)* or *VoIP Audio Services (VAS)* backend for the sound device (please see next entry below), and with these API's it is possible to control the audio routing on the phone. And with these backends, by default the audio routing will be set to the earpiece. Application may change the routing by calling `pjmedia_snd_aps_activate_loudspeaker()` 

But please also note that there are some known problems with some Nokia S60 3rd Edition devices with regard to switching to use the earpiece with APS, please see this [KIS000612 issue on Nokia forum](http://wiki.forum.nokia.com/index.php/Wiki_Home:) for more info.


### How can I enable Audio Proxy Server (APS) in my application?

Please follow the guideline in [this page](APS).

### I get "Panic KERN-EXEC 3" in Audio Server when running the application on emulator

We get this message on S60 3rd Edition FP1 emulator (on Carbide's console output):

 ```
Thread MMFAudioServer.exe::Local-01e5e324 Panic KERN-EXEC 3
```

This happens on subsequent (SIP) calls on the emulator. Restarting the emulator should fix it.

### I get one way audio when running the application on emulator

This is expected problem with the emulator (on all S60 3rd Edition versions up to FP1 at least). The Symbian streaming device backend on the emulator doesn't seem to be able to do full-duplex audio, and in our case, the recording direction always fails. PJSIP will report some error when opening the audio device, but otherwise the call should proceed okay (with one way audio).

### I get ICE negotiation failure when running the sample console application

We encountered this when running the sample console application with log verbosity greater than three. We suspect this is caused by the logging messages taking much of the CPU processing time, causing the ICE connectivity checks to time out. This was fixed by setting the console log verbosity to three.

Note that too many console logging messages will also disrupt the audio.

### I get device reboots, no audio, or distorted audio with APS

Symptoms:
 - device reboots itself when the application is trying to use the sound device (such as before call),
 - loss of audio, even though the log says that audio devices have been opened successfully, or
 - distorted audio

All of these problems may be caused by these:
 - Wrong APSServer version installed on your phone.
    - in one of our experiments, we built the application with APSServer 2.40(3) SDK while the version installed on FP1 phone is 2.31(0), and this caused the no audio problem.
 - This is related to [G.711 frame size variation issue](http://wiki.forum.nokia.com/index.php/KIS000796_-_Frame_length_variation_for_G.711_encoder) while our APS implementation *was* hardcoded to use 20ms G.711 frame size:
     - we suspect that running the application on devices which has 10ms frame size may crash the phone, or
     - if you're building the application with 10ms frame size and run it on device which has 20ms frame size, you will get distorted audio.

Solutions:
 - the frame size issue has been fixed by ticket #680/#690 which will be available on PJSIP release [milestone:release-1.1 1.1] and [milestone:release-1.0.2 1.0.2].
 - please use the latest APS version (currently 2.40(3)), and make sure the APSServer version installed on your device matches the APS SDK/plug-in when building the application.

### Socket operation send/receive returning `PJ_ECANCELLED` or`KErrServerBusy`

*_Update: ticket #1091 has increased the default limit to 32.*_

Symptoms:
 - network connection is fine and socket seems to be in connected state, but send/receive operation suddenly returns `PJ_ECANCELLED` while previously such operations has been succeeded
 - debugging the socket implementation shows that `KErrServerBusy` is returned by Symbian socket operation.

As mentioned in [RSocketServ::Connect()](http://developer.symbian.org/main/documentation/reference/s%5E3/doc_source/GT_tb92sf/esockserver/RSocketServClass.html#%3a%3aRSocketServ%3a%3aConnect%28TUint%29) reference manual, the maximum number of outstanding asynchronous operations for a Symbian socket server is limited, and the default limit is rather low, `KESockDefaultMessageSlots` == 8, and when the limit is reached, next socket asynchronous operation will return `KErrServerBusy`. In this case, the PJLIB socket implementation may switch the socket state to disconnected.

Solutions:

In the application, set the maximum number of outstanding asynchronous operation of a Symbian socket server to a higher number, such as 32, e.g:

```
pj_symbianos_params sym_params;
RSocketServ socket_server;
RConnection connection;

socket_server.Connect(32);
connection.Open(socket_server);
connection.Start();

// This must be done before pj_init() is called.
pj_bzero(&sym_params, sizeof(sym_params));
sym_params.rsocketserv = &socket_server;
sym_params.rconnection = &connection;
pj_symbianos_set_params(&sym_params);
```

### Various Carbide Load Failed/TRKProtocolPlugin error

Errors such as:
 - file I/O fault. makesis.exe returned with exit value == 1. The process cannot access the file because it is being used by another process.
 - TRKProtocolPlugin: Failed to download the specified file to target.
 - TRKProtocolPlugin: Failed to continue thread.
 - Target request failed: TRKProtocolPlugin: Can't connect to TRK (TRK may not be running on the phone or mismatch between selected and connected com port.).
 - Load Failed: TRKProtocolPlugin: Failed to launch the application  (Installing the application may have failed or dependent libraries may be missing)
 - Load Failed: TRKProtocolPlugin: Unable to install the application. If self signing, certificate could be invalid if your PC clock is ahead of your phone clock. If not, your developer certificate may be invalid or UID of your application may be invalid or already in use.

Please see [Common Problems](Getting-Started/Symbian#CommonProblems) section in the [Symbian Getting Started](Getting-Started/Symbian) wiki.

## iPhone OS Specific Questions
Problems such as:
 - Compilation error using iPhoneSimulator SDK version 3.2.
 - Sound not working in the simulator.

Please see [Common Problems](Getting-Started/iPhone#Commonproblems) section in the [iPhone Getting Started](Getting-Started/iPhone) wiki.



----

## Miscellaneous

Start with this small [PJSIP Python Tutorial](Python_SIP_Tutorial) page. It's not a comprehensive tutorial by any means, but hope that can give you a start.

### How can I use PJSIP in TCL?

Antonio F. Cano Damas and Mats Bengtsson have contributed TCL binding for PJSIP, please have a look in the [PJSIP Contribution](http://www.pjsip.org/contrib.htm) page.
