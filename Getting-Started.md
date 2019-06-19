DEVELOPMENT INSTRUCTIONS
----
This repository contains a script, ``develop.sh``, that helps developers improve this software with ease. It's general syntax looks like this:
::
  sh develop.sh <mode> [arguments]
  
The modes supported by the script are listed below:
 
``setup``
  Set up a Catkin workspace in your home directory to develop and compile ROS nodes. This workspace is named ``.workspace`` by default.
``new <superpackage> <package> [dependencies...]``
  Create a new ROS package in the ``packages`` folder, under the appropriate superpackage. If the superpackage doesn't exist it is created. All arguments after ``package`` are passed to ``catkin_create_pkg`` (these arguments are usually dependencies of the package). The newly created package is then symlinked into your workspace's ``src`` folder. If you've never run ``setup`` ensure that you do that before trying to make a new package, otherwise you won't have a workspace to develop in!
``link [-e, --except <packages...> | -o, --only <packages...>]``
  Create a symlink from all packages in the ``packages`` directory to the ``src`` directory of your workspace (so that you can build and test your software, without having to copy it into the workspace each time). You should execute this mode after creating a new workspace, or if you've renamed/reorganized the packages in ``packages``. If you've done this, you'll want to ``purge`` before running this command (see below), otherwise your ``src`` directory could contain broken symlinks to removed/renamed packages. Exclude specific packages with the ``-e`` or ``--except`` flag. Link specific packages with the ``-o`` or ``--only`` flag.
``purge``
  Remove all symlinked packages from ``src``.
``relink [-e, --except <packages...> | -o, --only <packages...>]``
  Purge all symlinked packages from ``src``, and then link all packages in ``packages``. Ignore specific packages with the ``-e`` or ``--except`` flag. Relink specific packages with the ``-o`` or ``--only`` flag.
``build``
  Call ``catkin_make`` in your workspace.
``install``
  Install all built packages into the install target in your workspace (via ``catkin_make install``).
``kill``
  Kill all running ROS nodes and ``roscore``.

EXAMPLES
----
Here are some example commands to get started.
::
  # Set up a new Catkin workspace.
  sh develop.sh setup
  
  # Create a new package in the superpackage 'autonomy' called 'ezrassor_swarm'.
  sh develop.sh new autonomy ezrassor_swarm
  
  # Link only your new package and 'ezrassor_launcher'.
  sh develop.sh link --only ezrassor_swarm ezrassor_launcher

  # Build your linked packages.
  sh develop.sh build

  # Something went wrong... relink all packages except 'ezrassor_swarm'.
  sh develop.sh relink --except ezrassor_swarm

  # Looks like you figured it out. Relink everything.
  sh develop.sh relink

  # Build and install your linked packages.
  sh develop.sh build
  sh develop.sh install

  