# w3 - A Web browser.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-w3 VERSION 1.42 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_w3 "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

file(GLOB _image_files "${CMAKE_CURRENT_SOURCE_DIR}/images/*.xpm"
                       "${CMAKE_CURRENT_SOURCE_DIR}/images/*.xbm")

xemacs_add_package(
  NAME w3
  VERSION 1.42
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES mail-lib xemacs-base ecrypto gnus net-utils sh-script fsf-compat eterm
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"
  AUTHOR_VERSION 4.0pre47

  ELCS
    css.elc devices.elc docomp.elc dsssl-flow.elc
    dsssl.elc images.elc socks.elc ssl.elc
    url-about.elc url-auth.elc url-cache.elc
    url-cid.elc url-cookie.elc url-dav.elc
    url-dired.elc url-domsuf.elc url-expand.elc
    url-file.elc url-ftp.elc url-future.elc
    url-gw.elc url-handlers.elc url-history.elc
    url-http.elc url-imap.elc url-irc.elc
    url-ldap.elc url-mailto.elc url-methods.elc
    url-misc.elc url-news.elc url-nfs.elc url-ns.elc
    url-parse.elc url-privacy.elc url-proxy.elc
    url-queue.elc url-util.elc url-vars.elc url.elc
    w3-cfg.elc w3-compat.elc w3-cus.elc
    w3-display.elc w3-emulate.elc w3-fast-parse.elc
    w3-forms.elc w3-hot.elc w3-hotindex.elc
    w3-imap.elc w3-java.elc w3-keymap.elc
    w3-latex.elc w3-menu.elc w3-mouse.elc
    w3-parse.elc w3-print.elc w3-props.elc
    w3-speak-table.elc w3-speak.elc w3-style.elc
    w3-toolbar.elc w3-vars.elc w3-widget.elc
    w3-xemac.elc w3.elc

  AUTOLOAD_PATH lisp

  PRELOADS -l advice -l cl-macs -l cus-face -l docomp -l url-parse.el
    -l url-vars.el -l w3-vars.el

  EXTRA_SOURCES BUGS HOWTO INSTALL README README.NT README.VMS TODO
    lisp/md5.el.upstream

  EXPLICIT_DOCS texi/w3-faq.txi texi/w3.txi

  DATA_FILES stylesheet ${_image_files} etc/publicsuffix.txt
  DATA_DEST "w3"
)
