    包括sysbench、tpcc、mysqlslap，具体参数需进一步调整:
    前置条件:安装sysbench,tpcc，mysqlslap这三个软件:

    # 性能测试 sysbench ---oltp
    def self.test_sysbench_oltp_prepare(conn,ip,port,password,sysbench_dir)
      system("#{conn} -e \'drop database if exists test_sysbench\'")
      system("#{conn} -e \'create database test_sysbench\'")
      system("/usr/local/bin/sysbench  --mysql-host=#{ip} --mysql-port=#{port} \
        --mysql-user=#{username} --mysql-password=#{password} --mysql-db=test_sysbench --oltp-tables-count=5 \
        --oltp-table-size=600000 --num-threads=5 --max-requests=100000 --report-interval=1 \
        --test=#{sysbench_dir}/sysbench/tests/db/oltp.lua prepare ")
    end

    def self.test_sysbench_oltp_run(env_init,ip,port,password,sysbench_dir)
      system("/usr/local/bin/sysbench  --mysql-host=#{ip} --mysql-port=#{port} \
        --mysql-user=#{username} --mysql-password=#{password} --mysql-db=test_sysbench --oltp-tables-count=5 \
        --oltp-table-size=600000 --num-threads=5 --max-requests=100000 --report-interval=1 \
        --test=#{sysbench_dir}/sysbench/tests/db/oltp.lua run")
    end


    # 跑sysbench的oltp中的prepare到run
    def self.test_sysbench_oltp(conn,ip,port,password,sysbench_dir)
      self.test_sysbench_prepare(conn,ip,port,password,sysbench_dir)
      self.test_sysbench_run(conn,ip,port,password,sysbench_dir)
    end


    # 性能测试 sysbench ---other操作 结果输出到logfilename中
    # TODO test
    def self.test_sysbench_all(conn,ip,port,password,flag_cleanup,sysbench_dir)
      system("#{conn} -e \'drop database if exists test_sysbench_all\'")
      system("#{conn} -e \'create database test_sysbench_all\'")
      
      oltp_sets = ["common","insert","oltp","parallel_prepare","select_random_points","update_index","delete","oltp_simple","select","select_random_ranges","update_non_index"]

      oltp_sets.each do |entry|

        oltp_logfilename = "#{log_path}_#{ip}_#{port}_#{entry}-"+Time.now.to_s+".txt"
        system("nohup /usr/local/bin/sysbench  --mysql-host=#{ip} --mysql-port=#{port} \
          --mysql-user=#{username} --mysql-password=#{password} --mysql-db=test_sysbench_all --oltp-tables-count=5 \
          --oltp-table-size=600000 --num-threads=2 --max-requests=1000000 --report-interval=1 \
          --test=#{sysbench_dir}/sysbench/tests/db/#{entry}.lua prepare > #{oltp_logfilename} &")
      
        system("nohup /usr/local/bin/sysbench  --mysql-host=#{ip} --mysql-port=#{port} \
          --mysql-user=#{username} --mysql-password=#{password} --mysql-db=test_sysbench_all --oltp-tables-count=5 \
          --oltp-table-size=600000 --num-threads=2 --max-requests=1000000 --report-interval=1 \
          --test=#{sysbench_dir}/sysbench/tests/db/#{entry}.lua run >> #{oltp_logfilename} &")

        if flag_cleanup
          system("nohup /usr/local/bin/sysbench  --mysql-host=#{ip} --mysql-port=#{port} \
            --mysql-user=#{username} --mysql-password=#{password} --mysql-db=test_sysbench_all --oltp-tables-count=5 \
            --oltp-table-size=600000 --num-threads=2 --max-requests=1000000 --report-interval=1 \
            --test=#{sysbench_dir}/sysbench/tests/db/#{entry}.lua cleanup >> #{oltp_logfilename} &")
        end 
        # prepare--->run--->cleanup
      end
    end

    # 性能测试 tcpp
    def self.test_tpcc_load(conn,ip,port,password,tpcc_dir)
      puts system("#{conn} -e \'drop database if exists test_tpcc; create database test_tpcc;\'")
      puts system("#{conn} -D test_tpcc < #{tpcc_dir}/create_table.sql")
      puts system("#{conn}  -D test_tpcc < #{tpcc_dir}/add_fkey_idx.sql")
      puts system("#{tpcc_dir}/tpcc_load -h #{ip} -d test_tpcc -u #{username} -p \"#{password}\" -P#{port} -w 10 ")
    end

    def self.test_tpcc_start(env_init,ip,port,cur_num,time_ins,password,tpcc_dir=)  
      puts system("#{tpcc_dir}/tpcc_start -u #{username} -h #{ip} -p \"#{password}\" -P#{port} -d test_tpcc  -w10 -c#{cur_num} -r10 -l#{time_ins}")
    end


    # 性能测试：mysqlslap
    def self.test_mysqlslap(env_init,ip,port,concurrency_ins=2,iterations_ins=1,query_ins=100000,sql_load_type='write')
      cmds = "nohup mysqlslap --host=#{ip} --user=#{username} --password=#{password} --port=#{port} --socket=#{datadir}/#{port}/mysql_#{port}.sock \
      --concurrency=#{concurrency_ins}\
      --iterations=#{iterations_ins}\
      --number-int-cols=10\
      --number-char-cols=10\
      -a\
      --auto-generate-sql-guid-primary\
      --auto-generate-sql-secondary-indexes=2\
      --number-of-queries=#{query_ins}\
      --auto-generate-sql-load-type=#{sql_load_type}\
      --engine=innodb\
      >> #{log_path}/res_mysqlslap_#{port}.txt &"
      puts system(cmds)
    end