pip install av==0.5.0

Will get possible error:

        from av._core import time_base, pyav_version as __version__
    ImportError: /usr/lib/aarch64-linux-gnu/libgomp.so.1: cannot allocate memory in static TLS block

this is a super hack: https://github.com/opencv/opencv/issues/14884#issuecomment-599852128

move `import av` to either the top or the bottom of imports...