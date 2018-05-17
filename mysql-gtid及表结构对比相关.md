
      def self.spec_gtid_time(node_infos,dir,binlogid,gtid_ins)
      nodes = []
      nodes.push(node_infos)

      cmds = "cd #{dir} && ../../bin/mysqlbinlog -vv  #{binlogid}| grep -w \'#{gtid_ins}\' -B3 | head -3 | awk \'{print $2}\'"
      res = SSHTools::Remote.multi_netssh_start_withreturn(nodes, cmds)
      
      tmp_time = nil
      res.each do |tmp|
        tmp_ip = tmp.at(0)
        tmp_time = tmp.at(1).split(' ').at(-1)
      end
      tmp_time
    end

    def self.spec_gtid_delay(tmp_slave_infosm,tmp_slave_infoss,dir,binlogid,gtid_ins)
      m_time = SSHTools::Results.spec_gtid_time(tmp_slave_infosm,dir,binlogid,gtid_ins)
      s_time = SSHTools::Results.spec_gtid_time(tmp_slave_infoss,dir,binlogid,gtid_ins)
      m_time_h = m_time.split(':').at(0).chomp
      m_time_m = m_time.split(':').at(1).chomp
      m_time_s = m_time.split(':').at(2).chomp

      s_time_h = s_time.split(':').at(0).chomp
      s_time_m = s_time.split(':').at(1).chomp
      s_time_s = s_time.split(':').at(2).chomp

      delay_h = (s_time_h.to_i - m_time_h.to_i)*3600
      delay_m = (s_time_m.to_i - m_time_m.to_i)*60
      delay_s = s_time_s.to_i - m_time_s.to_i

      delay = delay_h + delay_m + delay_s
      delay
    end


    def self.get_gtid_from_client_process(node_infos,basedir,channal_ins,line_num=20)
      nodes = []
      nodes.push(node_infos)
      cmds = "cd #{basedir}/log/#{channal_ins}/ && tail -#{line_num} client_process.log | grep -w \'Synced workload\' | head -1"
      
      res = SSHTools::Remote.multi_netssh_start_withreturn(nodes, cmds)
  
      real_gtid = nil
      
      # 只能够在主有写入的时候才能够返回，否则为空
      res.each do |tmp|
        tmp_ip = tmp.at(0)
        tmp_log = tmp.at(1).split(' ')
        tmp_date = tmp_log.at(0) 
        tmp_time = tmp_log.at(1)
        tmp_gitd_info = tmp_log.at(7)       
        
        # 解析gtid信息
        gtid_info = tmp_gitd_info.split(':')
        puts gtid_workload = gtid_info.at(0)
        puts gitd_binlog_file_from = gtid_info.at(1)
        puts gtid_binlog_pos_from = gtid_info.at(2)
        puts gitd_binlog_file_to = gtid_info.at(4)
        puts gtid_binlog_pos_to = gtid_info.at(5).split('(').at(0)

        puts gitd_uuid = gtid_info.at(5).split('(').at(1).split(':').at(0)
        puts gitd_no_uuid = tmp_gitd_info.split(',').at(0)

        puts gitd_gtid_end = gitd_no_uuid.split('-').at(-1)

        real_gtid = gitd_uuid+":"+gitd_gtid_end
        puts real_gtid
        
      end
      real_gtid
    end

    # 根据compare_res的信息给出不一致表结构、数据信息
    def self.get_inconsistent_tab_structure(conn_m,conn_s,case_tag='test',zip_flag=false)
      cmd = "rm -rf #{log_path}/get_inconsistent_tab_structure.log"
      system(cmd)
      cmd = "touch #{log_path}/get_inconsistent_tab_structure.log"
      system(cmd)

      txt = File.open("#{log_path}/data_inconsistant.log", 'r')
      txt_des = File.open("#{log_path}/get_inconsistent_tab_structure.log", 'w')
      
      inline = txt.readline.chomp
      until inline.nil?
        cmd = "#{conn_m} -e \'show create table #{inline}\'"
        res_m = `#{cmd}`
        cmd = "#{conn_s} -e \'show create table #{inline}\'"
        res_s = `#{cmd}`

        same_flag = false
        if res_m.eql?(res_s)
          same_flag = true
        end
        txt_des.write("#{inline}:\n")
        txt_des.write("M:#{res_m}\n")
        txt_des.write("S:#{res_s}\n")
        txt_des.write("-------->table_meta_same_flag = #{same_flag}<--------------\n\n")
        txt_des.write("--------------table_data--------------\n")
        cmd = "#{conn_m} -e \'select * from #{inline}\'"
        res_m = `#{cmd}`
        cmd = "#{conn_s} -e \'select * from  #{inline}\'"
        res_s = `#{cmd}`

        cmd = "#{conn_m} -e \'checksum table #{inline}\'"
        checksum_res_m = `#{cmd}`
        cmd = "#{conn_s} -e \'checksum table #{inline}\'"
        checksum_res_s = `#{cmd}`


        txt_des.write("M:#{res_m}\n")
        txt_des.write("#{checksum_res_m}\n\n")
        txt_des.write("S:#{res_s}\n")
        txt_des.write("#{checksum_res_s}\n\n")
        txt_des.write("=========================================\n")


        begin
        inline = txt.readline
        rescue Exception => e
          puts "To end of #{log_path}/data_inconsistant.log file!"
          txt_des.write("------------------------------------\n")
          txt_des.write("M:#{conn_m}\n")
          txt_des.write("S:#{conn_s}\n")
          txt.close
          txt_des.close
          break
        end
      end
      system("rm -rf #{error_log}/#{case_tag}/data_inconsistant.log")
      system("rm -rf #{error_log}/#{case_tag}/get_inconsistent_tab_structure.log")
      system("mkdir -p #{error_log}/#{case_tag}/")
      system("cp -f #{log_path}/data_inconsistant.log #{error_log}/#{case_tag}")
      system("cp -f #{log_path}/get_inconsistent_tab_structure.log #{error_log}/#{case_tag}")
      

      if zip_flag
       system("zip #{case_tag}.zip -r #{error_log}/#{case_tag}")
      end

    end

    # 读取主备的所有库表信息进行比较
    def self.compare_all_tab_structure(conn_m,conn_s)
      time_ins = Time.now().strftime("%Y-%m-%d %H:%M:%S").split(' ')
      time_file = time_ins.at(0).to_s+"_"+time_ins.at(1).to_s
      all_table_struct_inconsistant_record = "all_table_struct_inconsistant_#{time_file}_"+rand(10000).to_s
      cmd = "rm -f #{log_path}/#{all_table_struct_inconsistant_record}.txt"
      system(cmd)

      cmd = "touch #{log_path}/#{all_table_struct_inconsistant_record}.txt"
      system(cmd)

      all_database_set = "all_database_set_#{time_file}"+rand(10000).to_s
      all_tables = "all_tables_#{time_file}"+rand(10000).to_s

      cmd = "#{conn_m} -e \'show databases\' > #{log_path}/#{all_database_set}.log"
      puts cmd
      system(cmd)
      database_set = []
      txt = File.open("#{log_path}/#{all_database_set}.log", 'r')
      txt_des = File.open("#{log_path}/#{all_table_struct_inconsistant_record}.txt", 'w+')
      all_count_tab = 0
      all_same_count_tab = 0
      begin
      inline = txt.readline
      until inline.nil?
        case inline
        when /^Database$/i
          inline = txt.readline
        when /^information_schema$/i 
          inline = txt.readline
        when /^mysql$/i 
          inline = txt.readline
        when /^performance_schema$/i 
          inline = txt.readline
        when /^sys$/i 
          inline = txt.readline
        when /^ibdata$/i
          inline = txt.readline
        when /^test$/i
          inline = txt.readline
        when /^db_/i
          inline = txt.readline
        else
          database_set.push(inline)
          begin
          inline = txt.readline
          rescue Exception => e
            puts "To end of #{log_path}/#{all_database_set}.log file!"
            txt.close
            break
          end
        end
      end
      rescue Exception => e
        puts "To end of #{log_path}/#{all_database_set}.log file!"
        txt.close
      end

      i = 0
      while i < database_set.length do
        tmp_db = database_set.at(i)
        puts tmp_db

        cmd = "#{conn_m} -e \'use #{tmp_db}; show tables\' > #{log_path}/#{all_tables}.log"
        system(cmd)
        tables_set = []
        txt_tab = File.open("#{log_path}/#{all_tables}.log", 'r')
        begin
        inline = txt_tab.readline
        until inline.nil?
          case inline
          when /^Table.*_in_.*/i
            inline = txt_tab.readline
          else
            tables_set.push(inline)
            begin
            inline = txt_tab.readline
            rescue Exception => e
              puts "To end of #{log_path}/#{all_tables}.log file!"
              txt_tab.close
              break
            end
          end
        end
        rescue Exception => e
          puts "To end of #{log_path}/#{all_tables}.log file!"
          txt_tab.close
          i += 1
          next
        end

        j = 0
        while j < tables_set.length do
          
          inline = tables_set.at(j).chomp
          cmd = "#{conn_m} -e \'show create table #{tmp_db}.#{inline}\'"
          res_m = `#{cmd}`
          cmd = "#{conn_s} -e \'show create table #{tmp_db}.#{inline}\'"
          res_s = `#{cmd}`

          all_count_tab += 1
          downcase_res_m = res_m.strip.downcase
          downcase_res_s = res_s.strip.downcase
          if res_m.eql?(res_s)
            all_same_count_tab += 1
          elsif  downcase_res_m.eql?(downcase_res_m) or res_m =~ /.*default.*/i or res_s =~ /.*default.*/i
            txt_des.write("#{inline}>>>>>>>>>>>with default:\n")
            txt_des.write("M:#{res_m}\n")
            txt_des.write("S:#{res_s}\n")
            all_same_count_tab += 1
          else
            print "#{inline}:","M:#{res_m}","S:#{res_s}"
            txt_des.write("#{inline}:\n")
            txt_des.write("M:#{res_m}\n")
            txt_des.write("S:#{res_s}\n")
          end

          j += 1

        end
        i += 1
      end
      txt_des.close  
      print "All compared tables number:#{all_count_tab}"
      print "The same tables number:#{all_same_count_tab}"   
      assert_equal(all_count_tab,all_same_count_tab,"Not all table structure keep same") 
      system("rm -rf #{log_path}/#{all_tables}.log")
      system("rm -rf #{log_path}/#{all_database_set}.log")
    end