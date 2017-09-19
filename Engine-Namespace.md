This part of the design documentation covers the namespaces available.

For the sake of terminology, we use _namespace_ here to cover an isolated
grouping of names that are used to reference resources.  In its most practical
sense, it is used as a way of restricing where and how arcan and its various
components are allowed to access and create files on the computer it is running
on.

The following, rather intimidating figure, illustrates available namespaces and
how they are mapped.

![namespaces](images/namespaces.png)

The specific heuristics used to set the defaults are OS specific and related
code can be found in platform/ os name /paths.c and, to a lesser extent,
namespace.c. This is a rather legacy ridden feature from earlier versions where
we only had a _themepath_ (now RESOURCE\_APPL) and _resourcepath_(now
RESOURCE\_APPL\_SHARED).

To quickly describe the various namespaces and their intended role:

* RESOURCE\_APPL - The folder of the currently active appl and
  is treated as read-only. When an appl tries to load an image
  or a script file this is the first path that is searched.

* RESOURCE\_APPL\_SHARED - Read-only folder with shared
	data like icons, images and support scripts.

* RESOURCE\_APPL\_TEMP - By default, this is mapped to the same folder
  as the appl but is used in a read-write fashion. When an appl needs
  to update, create or delete images, text blocks or other data objects,
  this is the only place it is allowed to do so in. By default, this
  is mapped to the same path as RESOURCE\_APPL but can be remapped to
  disallow self-modifying appl behavior.

* RESOURCE\_APPL\_STATE - This namespace is read and write but restricted
  to the subset of features that involve frameserver state serialization.
  Some frameserver types permit saving and restoring state. State is
  an opaque data blob indiginous to a frameserver.

* RESOURCE\_SYS\_APPLBASE - Folder from which new appls can be selected
  from, meaning that appls that explicitly call `system_collapse` in order
  to switch to another appl, references this namespace. It is also used
  to define RESOURCE\_APPL during load time (RESOURCE\_SYS\_APPLBASE/applname)

* RESOURCE\_SYS\_APPLSTORE - Similar to SYS\_APPLBASE, but used for APPL\_TEMP
  and is by default equal to SYS\_APPLBASE. RESOURCE\_APPL\_TEMP is expanded
  as (RESOURCE\_SYS\_APPLBASE/applname)

* RESOURCE\_SYS\_APPLSTATE - Similar to SYS\_APPLBASE and SYS\_APPLSTORE and
  is by default defined as APPL\_SHARED/savestates (for legacy reasons).

* RESOURCE\_SYS\_FONT - Fonts can be referenced and embedded as part format
  strings passed to the `render_text` function call. By default, this is
  set to APPL\_SHARED/fonts (for legacy reasons) but in more sensitive
  settings one might want to redefine to a more controlled namespace
  due to the complexity involved in parsing and rendering fonts as
  a possible attack vector.

* RESOURCE\_SYS\_BIN - Points to the base path and prefix of the active
  built-in frameservers, e.g. /usr/bin/arcan\_frameserver. When an appl
  calls a function that implies spawning a frameserver, this is expanded
  along with possibly _archetype_ (decode, encode etc.) and later executed.

* RESOURCE\_SYS\_LIBS - Points to a folder where the set of allowed hijack
  libraries are present. This is used for launching targets that is defined
  as having interpositioned pre-loaded libs in the database.

* RESOURCE\_SYS\_DEBUG - Points to a folder where log and debug files will
  be generated. By default, it is sert to APPL\_SHARED/logs but one might
  want to point this elsewhere for monitoring, logging and debugging
  purposes.

There also exists a number of ways to redefine where these namespaces point.
The engine will refuse to start if not all required namespaces are mapped in
a valid way. If that happens, the engine will output a list of the current
mapping, indicating which ones that are missing, to help debugging.

The more common way of setting the namespaces come from the command-line
argument -t (which sets APPLBASE), -B (which sets SYS\_BIN) and -p (which
sets APPL\_SHARED).

They can also be set via the database in the 'arcan' appl keyspace, e.g.

     arcan_db add_appl_kv arcan path_appl /tmp

with the possible keys being:
    path_appl, path_resource, path_state, path_applbase, path_applstore,
    path_statebase, path_font, path_bin, path_lib, path_log

For posix- related platforms, there is also the option to use environment
variables to more finely define which namespaces points to where. These
environment variables are (ENV(NAMESPACE) pattern):

ARCAN\_APPLPATH(RESOURCE\_APPL), ARCAN\_RESOURCEPATH(RESOURCE\_APPL\_SHARED),
ARCAN\_APPLTEMPPATH(RESOURCE\_APPL\_TEMP), ARCAN\_APPLBASEPATH(RESOURCE\_SYS\_APPLBASE),
ARCAN\_STATEBASEPATH(RESOURCE\_SYS\_APPLSTATE),
ARCAN\_APPLSTOREPATH(RESOURCE\_SYS\_APPLSTORE), ARCAN\_FONTPATH(RESOURCE\_SYS\_FONT),
ARCAN\_BINPATH(RESOURCE\_SYS\_BIN), ARCAN\_LIBPATH(RESOURCE\_SYS\_LIBS),
ARCAN\_LOGPATH(RESOURCE\_SYS\_DEBUG).

It is not permitted for the running appl to traverse outside namespace
confinement, though this is platform implementation defined (some platforms do
not currently provide traversal protection).
