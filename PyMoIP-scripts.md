Scripts to be present in the home folder

# Start script

    #!/usr/bin/env bash
    SCRIPTDIR="PyMoIP_dir"
    BASEDIR="/home/pi/python/PyMoIP"
    cd
    cp "$SCRIPTDIR/banned.json" /tmp/banned.json
    cd $BASEDIR
    lxterminal -t Gateway -e 'bash -c "python3 -m Gateway --tcp 9000 --ws 9001 -i 192.168.168.40 -c ws://127.0.0.1:8764 -v ws://127.0.0.1:8765"'
    sleep 5
    cd
    bash -c "cd $SCRIPTDIR &&  ./PyMoIP_script.sh start all '$BASEDIR' $1 '$SCRIPTDIR'"



# Stop script

    #!/usr/bin/env bash
    SCRIPTDIR="PyMoIP_dir"
    cd
    bash -c "cd $SCRIPTDIR && ./PyMoIP_script.sh stop all"
    if [ "1" = "1" ] ; then
      sudo netstat -lpn|grep "tcp "|grep "/python3"|grep ":8999 "|
      while read -r g1 g2 g3 g4 g5 g6 g7
      do
        PID=$(echo "$g7"|cut -d/ -f 1)
        echo "G7=$g7"
        sudo netstat -lpn|grep "tcp "|grep "$PID/python3"
        echo "$0 ... Killing PID=$PID gateway on port 8999 and others."
        sudo kill -9 $PID
      done
    fi
    cd
    cp /tmp/banned.json "$SCRIPTDIR/banned.json"
    echo "Done"

# Restart script

    sh stopvdt.sh
    sh startvdt.sh


